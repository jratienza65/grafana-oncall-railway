ARG VERSION=v1.24.24
# Index digest of the VERSION tag; change both together, and keep engine/ and
# grafana/ (the plugin) on the same release.
ARG DIGEST=sha256:a3d3f2a08e9fb2c670ba8f32211bff5f95132636398f1e0f0f1617a03225e475

FROM ghcr.io/appwrite/grafana-oncall:${VERSION}@${DIGEST}

# Exits on purpose after CELERY_WORKER_SHUTDOWN_INTERVAL to recycle the
# worker; the service's restart policy must be "Always".
CMD ["./celery_with_exporter.sh"]
