# Grafana OnCall on Railway

Run [Grafana OnCall](https://github.com/appwrite/grafana-oncall) — on-call schedules, escalation
chains and alert grouping — on [Railway](https://railway.com), attached to a Grafana you already run.
Grafana archived the original project; this deploys the maintained
[appwrite fork](https://github.com/appwrite/grafana-oncall), pinned to v1.24.24.

There is no bundled Grafana. The template adds four services next to yours, and you add the OnCall
plugin to your own Grafana image.

## What you get

- **The OnCall engine and worker** — two thin Dockerfiles over the fork's image, pinned by digest.
  Migrations run on boot, before the web server starts.
- **Postgres and Redis** — Railway databases. Postgres holds all OnCall state; Redis is the queue and
  cache.
- **Generated secrets** — created once on the engine and referenced by the worker, so they always
  match.
- **Private by default** — no public domains. Grafana and the engine talk over Railway's private
  network.
- **A plugin build you can copy** — `grafana/` downloads the matching plugin, checks its sha256, bakes
  it in and provisions it.

## Deploy

1. Deploy the template into the **same project and environment as your Grafana**. The private network
   does not cross projects. Fill in the two inputs below. This does not touch or restart Grafana.
2. Wait for the engine to log `uWSGI http bound on 0.0.0.0:8080`. Celery can log
   `relation ... does not exist` until the first migrations finish. If a service sits in "waiting for
   dependencies", redeploy the engine, then celery.
3. Check that `oncall-celery` has restart policy **Always** and **one** replica.
4. [Connect Grafana](#connect-grafana).

### Template variables

| Variable (on `oncall-engine`) | Example | Purpose |
| --- | --- | --- |
| `GRAFANA_API_URL` | `http://grafana.railway.internal:3000` | Grafana's private address, which the engine calls |
| `GRAFANA_PUBLIC_URL` | `https://grafana.example.com` | The address people open; used for links in notifications |

Everything else is generated, referenced or fixed. The full list is under [Development](#development).

> ⚠️ **Warning**: never change `MIRAGE_SECRET_KEY` or `MIRAGE_CIPHER_IV` on a running install.
>
> They encrypt the tokens stored in Postgres, which become unreadable if either one changes.

## Connect Grafana

**Back up Grafana's volume first.** This restarts Grafana and writes plugin settings, a service
account and its token to its database. Every user in that Grafana organisation then appears in OnCall
with their Grafana role.

1. Set these on your Grafana service without deploying yet (`--skip-deploys`). If
   `GF_FEATURE_TOGGLES_ENABLE` already has a value, append to it.

   ```bash
   GF_FEATURE_TOGGLES_ENABLE=externalServiceAccounts
   GF_AUTH_MANAGED_SERVICE_ACCOUNTS_ENABLED=true
   GF_FEATURE_TOGGLES_ACCESSCONTROLONCALL=false
   ONCALL_API_URL=http://${{oncall-engine.RAILWAY_PRIVATE_DOMAIN}}:8080
   GRAFANA_INTERNAL_URL=http://${{RAILWAY_PRIVATE_DOMAIN}}:3000
   ```

2. Copy the plugin stage and the lines after the final `FROM` in
   [`grafana/Dockerfile`](grafana/Dockerfile), plus the
   [provisioning file](grafana/provisioning/plugins/grafana-oncall-app.yaml), into your Grafana image.
   Deploy it.

3. Install the plugin once, from inside the container (`railway ssh -s <grafana service>`). Pressing
   Connect on the plugin's configuration page does the same.

   ```bash
   A="Authorization: Basic $(printf %s:%s "$GF_SECURITY_ADMIN_USER" "$GF_SECURITY_ADMIN_PASSWORD" | base64)"
   P=http://127.0.0.1:3000/api/plugins/grafana-oncall-app/resources/plugin
   curl -s -X POST -H "$A" -H 'Content-Type: application/json' -d '{}' $P/install
   curl -s -H "$A" $P/status   # every pluginConnection entry should be "ok": true
   ```

4. Smoke test: create an Alertmanager integration and post a firing, then a resolved payload to its URL
   from inside the project. Send the same `groupKey` both times, or the second one opens a new group.

> ⚠️ **Warning**: Grafana does not start if the app is provisioned but its plugin is not loaded.
>
> It exits with `app provisioning error: plugin not installed`. The fork's plugin is unsigned, so the
> Dockerfile sets `GF_PLUGINS_ALLOW_LOADING_UNSIGNED_PLUGINS` itself. If your service already sets that
> variable, its value wins, so add `grafana-oncall-app` to it.

Don't install OnCall through `GF_PLUGINS_PREINSTALL`: it skips the checksum. And don't mount a volume
on `/var/lib/grafana`, which would hide the plugin; mount it elsewhere and set `GF_PATHS_DATA`.

## Upgrading

The engine, celery and plugin are released together and must match. Take the digest and checksum from
`release-manifest.json` in the [fork's release](https://github.com/appwrite/grafana-oncall/releases).

1. Back up `oncall-postgres`.
2. Bump `VERSION` and `DIGEST` in `engine/Dockerfile` and `celery/Dockerfile`, and `ONCALL_VERSION` and
   `ONCALL_PLUGIN_SHA256` in your Grafana image.
3. Deploy the engine first (it migrates), then celery and Grafana. Repeat the status check.

Dependency bots can bump the images but not the plugin, so don't merge their updates on their own.

## Architecture

| Service | Source | Persistent volume |
| --- | --- | --- |
| `oncall-engine` | `engine/` — migrations, then uwsgi on `8080` | — |
| `oncall-celery` | `celery/` — worker and scheduler, same image | — |
| `oncall-postgres` | Railway Postgres | ✓ |
| `oncall-redis` | Railway Redis | ✓ |

- **One celery replica only.** The scheduler runs inside the worker, so a second one duplicates
  periodic tasks.
- **Celery exits every 65 minutes on purpose** and Railway restarts it. Only a restart loop is a fault.
- **No start or pre-deploy commands.** A start command overrides the Dockerfile `CMD` and skips
  migrations.
- **Don't set `UWSGI_HTTP`.** `uwsgi.ini` already binds `8080`; a second listener exits with "Address in
  use".

## Known limitations

- The engine listens on IPv4 only. Older Railway environments can have an IPv6-only private network,
  where Grafana can't reach it.
- Integration URLs are private. Alert sources outside the project need a public address for the engine,
  which this template doesn't set up.
- Discord, Telegram and other chat integrations are not configured.
- The fork tests against Grafana 12.4.15 and 13.3.1. This repo was checked locally on 13.4.0.

## Development

```
engine/      oncall-engine
celery/      oncall-celery
grafana/     what to add to your Grafana image; not a template service
templates/   marketplace page
```

Service settings for the template. The names matter, because the variables reference them:

| Service | Root directory | Watch path | Settings |
| --- | --- | --- | --- |
| `oncall-engine` | `/engine` | `/engine/**` | Healthcheck `/health/` |
| `oncall-celery` | `/celery` | `/celery/**` | Restart policy Always, 1 replica, no healthcheck |

Generating a template from a project turns literal values into required inputs, while `${{…}}`
references survive. Put the literals below back as defaults and leave only the two Grafana URLs as
inputs.

`oncall-engine`:

```bash
GRAFANA_API_URL=http://grafana.railway.internal:3000
GRAFANA_PUBLIC_URL=https://grafana.example.com
PORT=8080
DJANGO_SETTINGS_MODULE=settings.helm
OSS=True
BASE_URL=http://${{RAILWAY_PRIVATE_DOMAIN}}:8080
DATABASE_TYPE=postgresql
DATABASE_HOST=${{oncall-postgres.PGHOST}}
DATABASE_PORT=${{oncall-postgres.PGPORT}}
DATABASE_NAME=${{oncall-postgres.PGDATABASE}}
DATABASE_USER=${{oncall-postgres.PGUSER}}
DATABASE_PASSWORD=${{oncall-postgres.PGPASSWORD}}
BROKER_TYPE=redis
REDIS_URI=${{oncall-redis.REDIS_URL}}/0
FEATURE_PROMETHEUS_EXPORTER_ENABLED=True
SECRET_KEY=${{secret(64)}}
MIRAGE_SECRET_KEY=${{secret(64)}}
MIRAGE_CIPHER_IV=${{secret(16, "abcdef0123456789")}}
PROMETHEUS_EXPORTER_SECRET=${{secret(32)}}
```

`oncall-celery`:

```bash
GRAFANA_API_URL=${{oncall-engine.GRAFANA_API_URL}}
GRAFANA_PUBLIC_URL=${{oncall-engine.GRAFANA_PUBLIC_URL}}
DJANGO_SETTINGS_MODULE=settings.helm
OSS=True
BASE_URL=http://${{oncall-engine.RAILWAY_PRIVATE_DOMAIN}}:8080
DATABASE_TYPE=postgresql
DATABASE_HOST=${{oncall-postgres.PGHOST}}
DATABASE_PORT=${{oncall-postgres.PGPORT}}
DATABASE_NAME=${{oncall-postgres.PGDATABASE}}
DATABASE_USER=${{oncall-postgres.PGUSER}}
DATABASE_PASSWORD=${{oncall-postgres.PGPASSWORD}}
BROKER_TYPE=redis
REDIS_URI=${{oncall-redis.REDIS_URL}}/0
FEATURE_PROMETHEUS_EXPORTER_ENABLED=True
SECRET_KEY=${{oncall-engine.SECRET_KEY}}
MIRAGE_SECRET_KEY=${{oncall-engine.MIRAGE_SECRET_KEY}}
MIRAGE_CIPHER_IV=${{oncall-engine.MIRAGE_CIPHER_IV}}
PROMETHEUS_EXPORTER_SECRET=${{oncall-engine.PROMETHEUS_EXPORTER_SECRET}}
CELERY_WORKER_QUEUE=default,critical,long,slack,telegram,mattermost,discord,webhook,retry,celery,grafana
CELERY_WORKER_CONCURRENCY=1
CELERY_WORKER_MAX_TASKS_PER_CHILD=100
CELERY_WORKER_SHUTDOWN_INTERVAL=65m
CELERY_WORKER_BEAT_ENABLED=True
```

Build any of them locally with `docker build ./engine`.
