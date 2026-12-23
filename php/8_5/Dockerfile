ARG VERSION=8.5.12
FROM php:${VERSION}-cli-alpine AS base

ARG IPE_PROCESSOR_COUNT=2

LABEL authors="Tomáš Vojík"
LABEL maintainer="Tomáš Vojík <vojik@esoul.cz>"

# Add PHP extension installer
COPY --from=ghcr.io/mlocati/php-extension-installer /usr/bin/install-php-extensions /usr/local/bin/

# Allow Composer to fall back to source installs when dist downloads fail.
RUN apk add --no-cache git

# Install slow, stable telemetry/RPC extensions in their own cacheable layer.
RUN install-php-extensions \
    opentelemetry \
    protobuf

# redis is pinned. install-php-extensions 2.13.4 (its last release: the project is discontinued) answers phpredis 6.4's new
# phpser prompt only if PECL's stable.txt says 6.4, but stable.txt still says 6.3.0 while pecl installs 6.4.0. The positional
# answers then shift, `--enable-redis-phpser=yes` fails with "Cannot find php_phpser_api.h", and the build breaks depending on
# the run (ci-images build 13; mlocati/docker-php-extension-installer#1414, closed without a fix). With the version named, the
# check and the install agree. Lift the pin when these images move to mlocati/install-php-extensions, its successor.
# Install some base extensions
RUN install-php-extensions \
    @composer \
    mbstring \
    bcmath \
    bz2 \
    calendar \
    exif \
    gd \
    gettext \
    igbinary \
    imap \
    intl \
    mysqli \
    opcache \
    pcov \
    pgsql \
    redis-6.4.0 \
    sockets \
    zip \
    zlib \
    sqlite3 \
    pdo_mysql \
    pdo_pgsql \
    pdo_sqlite \
    imagick \
    pcntl

# eSoul PHP configuration (build context is php/).
COPY conf.d/10-esoul-security.ini conf.d/20-esoul-ci.ini $PHP_INI_DIR/conf.d/

# Composer over SSH, for a private package or while GitHub's API fails: the client, GitHub's
# host keys, and an `ssh` that also starts for the uid Jenkins runs the container as (ssh/ssh).
# No key is in the image; it comes from the SSH agent Jenkins forwards.
RUN apk add --no-cache openssh-client-default nss_wrapper
COPY ssh/github_known_hosts /etc/ssh/ssh_known_hosts
COPY --chmod=755 ssh/ssh /usr/local/bin/ssh

# Create php user and group (available if needed, but don't switch to it by default)
# This allows the container to run as any user, which is important for CI/CD
# where mounted volumes may have different ownership
RUN addgroup -g 1000 php && \
    adduser -u 1000 -G php -s /bin/sh -D php

FROM node:lts-alpine AS node-source

FROM base AS node

# Install Node.js (LTS) via apk
RUN apk add --no-cache nodejs npm

# Copy pnpm from the official node image
COPY --from=node-source /usr/lib /usr/lib
COPY --from=node-source /usr/local/lib /usr/local/lib
COPY --from=node-source /usr/local/include /usr/local/include
COPY --from=node-source /usr/local/bin /usr/local/bin
COPY --from=node-source /opt /opt

ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
RUN npm install --global corepack@latest && corepack enable && corepack prepare pnpm@latest --activate
