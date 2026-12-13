# Build context is the REPOSITORY ROOT, not panel/backend: the API embeds
# scripts/restore-snapshot.sh at compile time.
#   docker build -f panel/backend/Dockerfile .
FROM rust:1.94-bookworm AS builder
WORKDIR /app/panel/backend
# The release profile uses full LTO: give the builder well over 4GB of RAM.
COPY panel/backend/Cargo.toml panel/backend/Cargo.lock ./
# Dummy main so the dependencies are cached in their own layer
RUN mkdir src && echo 'fn main() {}' > src/main.rs && cargo build --release --locked
COPY scripts/ /app/scripts/
COPY panel/backend/ ./
RUN touch src/main.rs && cargo build --release --locked

FROM debian:bookworm-slim
# curl is for the healthcheck
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && rm -rf /var/lib/apt/lists/*
COPY --from=builder /app/panel/backend/target/release/dockpanel-api /usr/local/bin/
# The binary defaults to 127.0.0.1:3080, unreachable from outside the container
ENV LISTEN_ADDR=0.0.0.0:3000
EXPOSE 3000
ENTRYPOINT ["dockpanel-api"]
