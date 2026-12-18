FROM us-docker.pkg.dev/macpaw-devops/nix/base/php:8.5.14-r0

RUN apk add --no-cache postgresql-dev \
    && docker-php-ext-install pdo_pgsql pgsql

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /app
