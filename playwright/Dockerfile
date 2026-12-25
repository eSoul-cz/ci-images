# The Node 26 binary for the `node26` target. The Playwright image ships Node 26 since 1.66; the target keeps the
# `node26` tag for the applications that already use it and pins the major version should the base image change.
FROM node:26-bookworm-slim AS node26-binary

FROM mcr.microsoft.com/playwright:v1.66.1-noble AS base

LABEL authors="Tomáš Vojík"
LABEL maintainer="Tomáš Vojík <vojik@esoul.cz>"

# Install pnpm. Node 25 and later ship without corepack, so it comes from npm, as in the node and php images. The image's
# global yarn holds /usr/local/bin/yarn, which corepack's own yarn shim replaces.
ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
RUN npm uninstall --global yarn \
    && npm install --global corepack@latest \
    && corepack enable \
    && corepack prepare pnpm@latest --activate

# Same image with Node 26 for applications that need it (`engines`). The binary replaces the image's
# /usr/local/bin/node; npm, corepack and pnpm stay those of the base image and run on Node 26.
FROM base AS node26
COPY --from=node26-binary /usr/local/bin/node /usr/local/bin/node
RUN node --version | grep -q '^v26\.'
