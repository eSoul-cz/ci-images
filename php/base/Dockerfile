ARG VERSION=8.5.12
FROM php:${VERSION}-fpm-alpine AS base

ARG IPE_PROCESSOR_COUNT=2

LABEL authors="Tomas Vojik"
LABEL maintainer="Tomas Vojik <vojik@esoul.cz>"

# Add PHP extension installer
COPY --from=ghcr.io/mlocati/php-extension-installer /usr/bin/install-php-extensions /usr/local/bin/

# Install slow, stable telemetry/RPC extensions in their own cacheable layer.
RUN install-php-extensions \
    protobuf \
    opentelemetry

# Install base extensions
RUN install-php-extensions \
    mbstring \
    bcmath \
    igbinary \
    intl \
    opcache \
    sockets \
    zip

# eSoul PHP configuration (build context is php/).
COPY conf.d/10-esoul-security.ini conf.d/20-esoul-runtime.ini $PHP_INI_DIR/conf.d/

# For `composer install` while an application image is built: git and an SSH client with
# GitHub's host keys, so a private package, or any package while GitHub's API fails, can be
# cloned through the SSH agent of the build (RUN --mount=type=ssh). No key is in the image.
RUN apk add --no-cache git openssh-client-default
COPY ssh/github_known_hosts /etc/ssh/ssh_known_hosts

# ── Laravel minimal ──────────────────────────────────────────────────────────
FROM base AS laravel-minimal

# redis is pinned. install-php-extensions 2.13.4 (its last release: the project is discontinued) answers phpredis 6.4's new
# phpser prompt only if PECL's stable.txt says 6.4, but stable.txt still says 6.3.0 while pecl installs 6.4.0. The positional
# answers then shift, `--enable-redis-phpser=yes` fails with "Cannot find php_phpser_api.h", and the build breaks depending on
# the run (ci-images build 13; mlocati/docker-php-extension-installer#1414, closed without a fix). With the version named, the
# check and the install agree. Lift the pin when these images move to mlocati/install-php-extensions, its successor.
# pcntl: a queue worker enforces `--timeout` with an alarm signal; without the extension a job
# that hangs blocks its worker for good.
# gettext: the `i18n` template addon (ADR-0007 in esoul-infrastructure) uses the native driver of
# `lsr/translations`, which reads compiled .mo catalogs through the gettext extension.
RUN install-php-extensions \
    pdo_sqlite \
    pdo_mysql \
    sqlite3 \
    redis-6.4.0 \
    pcntl \
    gettext

# ── Laravel ──────────────────────────────────────────────────────────────────
FROM laravel-minimal AS laravel

RUN install-php-extensions \
    gd \
    imagick \
    exif
