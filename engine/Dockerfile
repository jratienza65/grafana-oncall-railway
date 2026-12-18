ARG VERSION=v1.24.24
# Index digest of the VERSION tag; change both together, and keep celery/ and
# grafana/ (the plugin) on the same release.
ARG DIGEST=sha256:a3d3f2a08e9fb2c670ba8f32211bff5f95132636398f1e0f0f1617a03225e475

FROM ghcr.io/appwrite/grafana-oncall:${VERSION}@${DIGEST}

# Migrations run before the web server; a failed migration crashes the
# container, the healthcheck fails and Railway keeps the previous deployment.
# uwsgi.ini binds 0.0.0.0:8080. Do not add UWSGI_HTTP: a second listener on
# the same port makes uwsgi exit with "Address in use".
CMD ["sh", "-c", "python manage.py migrate --noinput && exec uwsgi --ini uwsgi.ini"]
