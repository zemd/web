# syntax=docker/dockerfile:1

FROM ghcr.io/zizmorcore/zizmor:1.34.0@sha256:7f345fd799c6c70a228d2e32e36cd5cf679fd622bc4431bc9cd8a8c02cda27c3 AS zizmor

FROM mcr.microsoft.com/devcontainers/javascript-node:5-26-bookworm@sha256:001e44cb39fceaafcd8ee3cca2e0005399a78694b26e7682acf9dece827ea7e6

COPY --from=zizmor /usr/bin/zizmor /usr/local/bin/zizmor

RUN zizmor --version

USER node
