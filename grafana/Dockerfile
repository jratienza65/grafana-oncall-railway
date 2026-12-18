# Example, not a template service: what your existing Grafana image needs.
# Copy the oncall-plugin stage and the lines after the final FROM into it.
ARG VERSION=13.4.0
# Index digest of the VERSION tag; change both together.
ARG DIGEST=sha256:0dcf4655bb133fe9f477dadc16c89b28d3da234b4598221ea693c391ac0d68b2

# Must be the same release as engine/ and celery/.
ARG ONCALL_VERSION=1.24.24
ARG ONCALL_PLUGIN_SHA256=cde88126bc24d228064ac74cad674dcd3fbf92d2f253e36707d52fa2c4ba5e1e

FROM grafana/grafana:${VERSION}@${DIGEST} AS oncall-plugin
ARG ONCALL_VERSION
ARG ONCALL_PLUGIN_SHA256
USER root
RUN curl -fsSLo /tmp/oncall.zip \
      "https://github.com/appwrite/grafana-oncall/releases/download/v${ONCALL_VERSION}/grafana-oncall-app-${ONCALL_VERSION}.zip" \
 && echo "${ONCALL_PLUGIN_SHA256}  /tmp/oncall.zip" | sha256sum -c - \
 && mkdir -p /plugins \
 && unzip -q /tmp/oncall.zip -d /plugins \
 && test -f /plugins/grafana-oncall-app/plugin.json

FROM grafana/grafana:${VERSION}@${DIGEST}

# A volume on /var/lib/grafana would hide this folder. Mount the volume
# elsewhere and point GF_PATHS_DATA at it (e.g. /data/grafana).
COPY --from=oncall-plugin --chown=472:0 /plugins/grafana-oncall-app /var/lib/grafana/plugins/grafana-oncall-app

# The fork's build is unsigned. The allowance ships with the plugin because
# Grafana refuses to start when a provisioned app is not loaded.
ENV GF_PLUGINS_ALLOW_LOADING_UNSIGNED_PLUGINS=grafana-oncall-app

COPY provisioning/plugins/grafana-oncall-app.yaml /etc/grafana/provisioning/plugins/grafana-oncall-app.yaml
