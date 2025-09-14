# is alpine faster?
FROM php:8.4-fpm

# remove something?
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libpq-dev \
    libzip-dev \
    zip \
    && docker-php-ext-install pdo pdo_mysql zip bcmath

# no composer install?

RUN mkdir /app
VOLUME /app
WORKDIR /app

EXPOSE 8080

CMD php artisan serve --host=0.0.0.0 --port=8080