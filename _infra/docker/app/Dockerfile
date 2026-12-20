FROM composer:2.11.4 AS composer

FROM node:24.24.0-bookworm AS node

FROM php:8.4.29-cli-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        bash \
        curl \
        default-mysql-client \
        git \
        libfreetype6-dev \
        libjpeg62-turbo-dev \
        libonig-dev \
        libxml2-dev \
        libzip-dev \
        libpng-dev \
        procps \
        redis-tools \
        unzip \
        zip \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install \
        bcmath \
        gd \
        mbstring \
        pcntl \
        pdo_mysql \
        sockets \
        xml \
        zip \
    && pecl install pcov-1.0.12 \
    && pecl install redis-6.3.0 \
    && docker-php-ext-enable pcov redis \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

COPY --from=composer /usr/bin/composer /usr/bin/composer
COPY --from=node /usr/local/ /usr/local/

WORKDIR /workspace/code
