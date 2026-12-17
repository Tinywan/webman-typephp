FROM tinywan/typephp-builder:0.10.2-glibc@sha256:c1754152b83f317b1b91935b9f415051e16e94ab5c9cd889bcdd3e612da52a9e

LABEL org.opencontainers.image.title="TypePHP Webman Builder"
LABEL org.opencontainers.image.description="Linux x86_64 glibc portable-dir builder"

COPY entrypoint.sh /entrypoint.sh
RUN chmod 0755 /entrypoint.sh

WORKDIR /workspace
ENTRYPOINT ["/entrypoint.sh"]
