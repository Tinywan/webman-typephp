FROM tinywan/typephp-linux-x64:v0.10.1@sha256:893287824775bb377288e228f8d29094572554a521e44d9f3c440ded4fc88301

LABEL org.opencontainers.image.title="TypePHP Webman Builder"
LABEL org.opencontainers.image.description="Linux x86_64 glibc portable-dir builder"

COPY entrypoint.sh /entrypoint.sh
RUN chmod 0755 /entrypoint.sh

WORKDIR /workspace
ENTRYPOINT ["/entrypoint.sh"]
