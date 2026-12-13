FROM php:8.2-apache
RUN a2enmod rewrite.load
RUN docker-php-ext-install pdo_mysql
COPY src/ /var/www/html