# =============================================================================
# Stacks Core Dockerfile - Supports both Git builds and Local binaries
# =============================================================================
# Usage:
#   Git build (default):    make build
#   Local binaries:         USE_LOCAL_BINARIES=true make build
#
# When using local binaries, first copy your compiled binaries to:
#   docker/stacks/stacks-node-local
#   docker/stacks/stacks-signer-local
#
# Example workflow for local binaries:
#   1. Build stacks-core locally:
#      cd /path/to/stacks-core
#      cargo build --features monitoring_prom,slog_json --bin stacks-node --bin stacks-signer
#
#   2. Copy binaries to hacknet:
#      cp target/debug/stacks-node /path/to/hacknet/docker/stacks/stacks-node-local
#      cp target/debug/stacks-signer /path/to/hacknet/docker/stacks/stacks-signer-local
#
#   3. Build and run:
#      USE_LOCAL_BINARIES=true make build-no-cache
#      USE_LOCAL_BINARIES=true make genesis
# =============================================================================

# -----------------------------------------------------------------------------
# Stage 1: Build from Git (used when USE_LOCAL_BINARIES is not set)
# -----------------------------------------------------------------------------
FROM rust:bookworm AS builder

ARG STACKS_CORE_BASE_BRANCH=master

RUN echo "Building Stacks Core from branch: $STACKS_CORE_BASE_BRANCH"

# Clone the specified branch from GitHub
RUN git clone --branch $STACKS_CORE_BASE_BRANCH --single-branch --depth=1 https://github.com/simone-stacks/stacks-core.git /code/stacks-core
WORKDIR /code/stacks-core
RUN apt-get update && apt-get install -y git libclang-dev llvm

# Build stacks-node and stacks-signer
RUN cargo build --features monitoring_prom,slog_json --bin stacks-node --bin stacks-signer

# -----------------------------------------------------------------------------
# Stage 2a: stacks-node from Git build
# -----------------------------------------------------------------------------
FROM debian:bookworm-slim AS stacks-node
RUN apt-get update \
    && apt-get install -y ca-certificates --no-install-recommends \
    && apt-get clean && rm -rf /var/lib/apt/lists/*
RUN mkdir /data
COPY --from=builder /code/stacks-core/target/debug/stacks-node /usr/local/bin/stacks-node
STOPSIGNAL SIGTERM

# -----------------------------------------------------------------------------
# Stage 2b: stacks-signer from Git build
# -----------------------------------------------------------------------------
FROM debian:bookworm-slim AS stacks-signer
RUN apt-get update \
    && apt-get install -y ca-certificates --no-install-recommends \
    && apt-get clean && rm -rf /var/lib/apt/lists/*
RUN mkdir /data
COPY --from=builder /code/stacks-core/target/debug/stacks-signer /usr/local/bin/stacks-signer
STOPSIGNAL SIGTERM

# -----------------------------------------------------------------------------
# Stage 3a: stacks-node from Local binaries
# Note: Uses debian:trixie-slim for newer GLIBC compatibility with host-built binaries
# -----------------------------------------------------------------------------
FROM debian:trixie-slim AS stacks-node-local
RUN apt-get update \
    && apt-get install -y ca-certificates --no-install-recommends \
    && apt-get clean && rm -rf /var/lib/apt/lists/*
RUN mkdir /data
COPY stacks-node-local /usr/local/bin/stacks-node
RUN chmod +x /usr/local/bin/stacks-node
STOPSIGNAL SIGTERM

# -----------------------------------------------------------------------------
# Stage 3b: stacks-signer from Local binaries
# Note: Uses debian:trixie-slim for newer GLIBC compatibility with host-built binaries
# -----------------------------------------------------------------------------
FROM debian:trixie-slim AS stacks-signer-local
RUN apt-get update \
    && apt-get install -y ca-certificates --no-install-recommends \
    && apt-get clean && rm -rf /var/lib/apt/lists/*
RUN mkdir /data
COPY stacks-signer-local /usr/local/bin/stacks-signer
RUN chmod +x /usr/local/bin/stacks-signer
STOPSIGNAL SIGTERM
