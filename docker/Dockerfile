FROM tinywan/typephp-builder:0.10.1-glibc@sha256:5cd3687a2ae68d4ac1194e23600ef6ff9d89efd777d321e601dcac162f180c5b

LABEL org.opencontainers.image.title="TypePHP Webman Builder"
LABEL org.opencontainers.image.description="Linux x86_64 glibc portable-dir builder"

COPY entrypoint.sh /entrypoint.sh
RUN chmod 0755 /entrypoint.sh

WORKDIR /workspace
ENTRYPOINT ["/entrypoint.sh"]
