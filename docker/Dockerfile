FROM tinywan/typephp-linux-x64:v0.9.4@sha256:c3ffce7cdee875715ce92224bfd4d64b522443ccc11e239dee1679f9bc5216e7

LABEL org.opencontainers.image.title="TypePHP Webman Builder"
LABEL org.opencontainers.image.description="Linux x86_64 glibc portable-dir builder"

COPY entrypoint.sh /entrypoint.sh
RUN chmod 0755 /entrypoint.sh

WORKDIR /workspace
ENTRYPOINT ["/entrypoint.sh"]
