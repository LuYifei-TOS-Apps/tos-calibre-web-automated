FROM --platform=$BUILDPLATFORM golang:1.27.4-alpine@sha256:70bd7ddea8b6cbe5d6943cde279d6b67feb10cc924fb9100d1d8757c1575b280 AS kepubify
WORKDIR /src
ARG TARGETARCH
RUN go mod init tos.local/kepubify-build \
    && go get github.com/pgaskin/kepubify/v4/cmd/kepubify@v4.0.4 golang.org/x/text@v0.41.0 \
    && CGO_ENABLED=0 GOOS=linux GOARCH=$TARGETARCH go build -trimpath -o /kepubify github.com/pgaskin/kepubify/v4/cmd/kepubify

FROM ghcr.io/crocodilestick/calibre-web-automated:v4.0.8@sha256:5e00373854247750cc3e4479b492ae09293ff5e06ed10177f226634d97888679 AS runtime
USER root
COPY ingest.patch /tmp/ingest.patch
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get -y upgrade && apt-get install -y --no-install-recommends patch \
    && patch --fuzz=0 -d / -p1 < /tmp/ingest.patch \
    && rm /tmp/ingest.patch && rm -rf /var/lib/apt/lists/*
RUN /lsiopy/bin/python -m pip install --no-cache-dir --upgrade 'pillow>=13.0.0' 'certifi>=2026.10.18' 'brotli>=1.2.1' pypdf \
    && rm /lsiopy/lib/python3.13/site-packages/slapdtest/certs/client.key /lsiopy/lib/python3.13/site-packages/slapdtest/certs/server.key
SHELL ["/bin/bash", "-eo", "pipefail", "-c"]
RUN groupmod -o -g 1000 abc && usermod -o -u 1000 -g 1000 -d /config abc \
    && /app/calibre/calibre_postinstall \
    && ln -sf /defaults/policy.xml /etc/ImageMagick-6/policy.xml \
    && install -d -o abc -g abc /run /app/calibre-web-automated/{cps/cache,metadata_change_logs,metadata_temp} \
    && sed -i 's/s6-setuidgid abc //g' /etc/s6-overlay/s6-rc.d/{svc-calibre-web-automated,cwa-init,cwa-checksum-backfill,metadata-change-detector}/run \
    && sed -i '/^rm -rf \/etc\/ImageMagick-6\/policy.xml$/d; /^ln -s \/defaults\/policy.xml /d' /etc/s6-overlay/s6-rc.d/cwa-init/run
# Writable application state lives in /config or in the two application cache directories.
COPY rootless.patch /tmp/rootless.patch
RUN patch --fuzz=0 -d / -p1 < /tmp/rootless.patch && rm /tmp/rootless.patch \
    && chown abc:abc /app/calibre-web-automated/dirs.json \
    && ln -s /config/.stable-release /app/CWA_STABLE_RELEASE
COPY security-requirements.txt /tmp/security-requirements.txt
RUN /lsiopy/bin/python -m pip install --no-cache-dir --upgrade -r /tmp/security-requirements.txt \
    && /lsiopy/bin/python -m pip check
COPY --from=kepubify /kepubify /usr/bin/kepubify
# Export only the effective filesystem. The upstream layers contain slapdtest private-key fixtures.
FROM scratch
COPY --from=runtime / /
LABEL org.opencontainers.image.source="https://github.com/LuYifei-TOS-Apps/tos-calibre-web-automated" \
      org.opencontainers.image.licenses="GPL-3.0-or-later"
ENV PATH=/lsiopy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin \
    HOME=/config LANGUAGE=en_US.UTF-8 LANG=en_US.UTF-8 TERM=xterm \
    S6_CMD_WAIT_FOR_SERVICES_MAXTIME=0 S6_VERBOSITY=1 S6_STAGE2_HOOK=/docker-mods \
    VIRTUAL_ENV=/lsiopy CALIBRE_CONFIG_DIR=/config/.config/calibre LSIO_NON_ROOT_USER=1
WORKDIR /config
VOLUME ["/config", "/calibre-library", "/cwa-book-ingest"]
EXPOSE 8083
USER 1000:1000
ENTRYPOINT ["/init"]
