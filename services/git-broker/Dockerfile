# syntax=docker/dockerfile:1.20.0

# Build stage: compile the broker into a standalone executable with Bun 1.5.
FROM oven/bun:1.5.0-slim AS build

WORKDIR /app

COPY package.json package.json
COPY tsconfig.json tsconfig.json
RUN bun install

COPY server.ts server.ts
RUN bun run build

# Runtime stage: no Bun runtime or node_modules, only the compiled broker plus
# the git and ssh binaries it shells out to.
FROM debian:bookworm-slim

# Use a dedicated uid so the shared mitm namespace can allow outbound SSH only
# for this broker process and keep that exception away from the workspace.
RUN apt-get update && \
    apt-get install -y --no-install-recommends git openssh-client ca-certificates && \
    rm -rf /var/lib/apt/lists/* && \
    useradd --uid 10001 --create-home --shell /usr/sbin/nologin broker

COPY --from=build /app/dist/git-broker /usr/local/bin/git-broker

USER broker

CMD ["/usr/local/bin/git-broker"]
