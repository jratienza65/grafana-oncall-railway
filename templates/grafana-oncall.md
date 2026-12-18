# Deploy and Host Grafana OnCall on Railway

Grafana OnCall handles on-call schedules, escalation chains and alert grouping. This template runs the maintained appwrite fork next to a **Grafana you already run on Railway**. It does not include a Grafana.

## About Hosting Grafana OnCall

The template creates four services: the OnCall engine, a background worker, Postgres and Redis. Deploy it into the same project and environment as your Grafana, since the two talk over Railway's private network. You provide two inputs: Grafana's private address and its public one. Secrets are generated, and database migrations run on boot. Deploying does not change your Grafana; to finish, you add the OnCall plugin to your Grafana image and restart it once. The source repository has a Dockerfile to copy and the steps to follow.

## Common Use Cases

- On-call rotations and escalation for alerts from a self-hosted Grafana
- Grouping, acknowledging and resolving Alertmanager alerts in one place
- Keeping on-call data in your own Postgres

## Dependencies for Grafana OnCall Hosting

- A Grafana service in the same Railway project and environment, built from an image you can change
- Admin access to that Grafana, to install the plugin

### Deployment Dependencies

- [Template source repository](https://github.com/jratienza65/grafana-oncall-railway) — the services, and how to connect Grafana
- [appwrite/grafana-oncall](https://github.com/appwrite/grafana-oncall) — the OnCall fork and its releases

### Implementation Details

The engine and worker run the same image, pinned by digest to v1.24.24. The Grafana plugin must be the same release. Run one worker replica only, because the scheduler runs inside it. Nothing gets a public domain.

## Why Deploy Grafana OnCall on Railway?

Railway is a singular platform to deploy your infrastructure stack. Railway will host your infrastructure so you don't have to deal with configuration, while allowing you to vertically and horizontally scale it.

By deploying Grafana OnCall on Railway, you are one step closer to supporting a complete full-stack application with minimal burden. Host your servers, databases, AI agents, and more on Railway.
