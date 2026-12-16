ARG VERSION=8.5.12
# RoadRunner v3 (v6 plugins); renovate.json5 keeps Renovate off the older, higher-numbered 2025.x releases.
ARG ROADRUNNER_VERSION=3.5.0

FROM ghcr.io/roadrunner-server/roadrunner:${ROADRUNNER_VERSION} AS roadrunner-binary
FROM php:${VERSION}-cli-alpine AS runtime

ARG IPE_PROCESSOR_COUNT=2

LABEL authors="Tomas Vojik"
LABEL maintainer="Tomas Vojik <vojik@esoul.cz>"

COPY --from=ghcr.io/mlocati/php-extension-installer:2.13.4@sha256:584fcc217b94a10187367552f6571cd8680ee4bf22bd752f1087a7d55e35e7de /usr/bin/install-php-extensions /usr/local/bin/

# Keep slow, stable telemetry/RPC extensions in their own cacheable layer.
RUN install-php-extensions \
    protobuf \
    opentelemetry

# Application runtime contract. Core extensions such as curl, fileinfo,
# SimpleXML, and zlib are supplied by the official PHP image.
RUN install-php-extensions \
    bcmath \
    mbstring \
    pdo_sqlite \
    pdo_mysql \
    sqlite3 \
    opcache \
    redis \
    igbinary \
    zip \
    sockets \
    gd \
    intl \
    gettext \
    exif

# eSoul PHP configuration (build context is php/). Workers are long-lived CLI
# processes, so they need the CLI opcache.
COPY conf.d/10-esoul-security.ini conf.d/20-esoul-runtime.ini $PHP_INI_DIR/conf.d/
ENV PHP_OPCACHE_ENABLE_CLI=1

# For `composer install` while an application image is built: git and an SSH client with
# GitHub's host keys, so a private package, or any package while GitHub's API fails, can be
# cloned through the SSH agent of the build (RUN --mount=type=ssh). No key is in the image.
RUN apk add --no-cache git openssh-client-default
COPY ssh/github_known_hosts /etc/ssh/ssh_known_hosts

WORKDIR /app

FROM runtime AS roadrunner

COPY --from=roadrunner-binary /usr/bin/rr /usr/local/bin/rr
