# Radicale version = tag of the official image (ghcr.io/kozea/radicale).
# Independent from the add-on version in config.yaml.
ARG RADICALE_VERSION=3.9.3
FROM ghcr.io/kozea/radicale:${RADICALE_VERSION}

# The official image runs as user "radicale" (uid 1000). run.sh needs root to
# read /data/options.json and fix permissions, then drops back to "radicale".
USER root
RUN apk add --no-cache jq

COPY run.sh /run.sh
RUN chmod 755 /run.sh

EXPOSE 5232

# Replace the upstream CMD (--hosts ...); run.sh sets everything in its own config.
CMD []
ENTRYPOINT ["/run.sh"]
