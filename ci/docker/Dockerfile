FROM php:8.5.13-apache-trixie@sha256:256c25149bca6639f538ece3c5dda90684409227dec546b87ca174950569b8f1

# Apply stable Debian fixes published since the pinned PHP image was built.
RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get upgrade -y --no-install-recommends && \
    apt-get install -y --no-install-recommends libzip-dev libzip5 unzip zip && \
    docker-php-ext-install -j"$(nproc)" pdo_mysql zip && \
    apt-get purge -y --auto-remove $PHPIZE_DEPS libc6-dev linux-libc-dev libzip-dev && \
    rm -rf /var/lib/apt/lists/* && \
    a2enmod rewrite

ADD --checksum=sha256:564e8ef1c09f08d3e3244b652e61379ee5153a8ea014debce0490ac9f81ec8de --chmod=755 https://getcomposer.org/download/2.11.4/composer.phar /usr/local/bin/composer

# Keep dependency installation cached when application source changes.
COPY --chown=www-data:www-data composer.json composer.lock /var/www/html/

# Change document root to /var/www/html/public
ENV APACHE_DOCUMENT_ROOT=/var/www/html/public
RUN sed -ri -e 's!/var/www/html!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/sites-available/*.conf
RUN sed -ri -e 's!/var/www/!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/apache2.conf /etc/apache2/conf-available/*.conf

# Use php.ini for production
RUN mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"

# Change variables_order to load .env file
RUN echo 'variables_order = "EGPCS"' >> $PHP_INI_DIR/conf.d/user.ini

# Install wait-for-it.sh to wait for db available at start
ADD https://raw.githubusercontent.com/vishnubob/wait-for-it/81b1373f17855a4dc21156cfe1694c31d7d1792e/wait-for-it.sh /usr/local/bin/
RUN echo 'b7a04f38de1e51e7455ecf63151c8c7e405bd2d45a2d4e16f6419db737a125d6  /usr/local/bin/wait-for-it.sh' | sha256sum -c - && \
    chmod 700 /usr/local/bin/wait-for-it.sh

# Change workdir and user for "composer install"
WORKDIR /var/www/html
RUN mkdir -p \
    private/cache/database/cache \
    private/cache/database/proxy \
    private/cache/export/log \
    private/cache/sessions \
    private/cache/templates \
    uploads && \
    chown www-data:www-data /var/www/html && \
    chown -R www-data:www-data private/cache uploads
USER www-data
RUN composer install --no-dev --no-cache --prefer-dist --no-interaction

COPY --chown=www-data:www-data . /var/www/html/
COPY ./ci/docker/docker-entrypoint.sh /usr/local/bin/
EXPOSE 80
USER root
ENTRYPOINT [ "docker-entrypoint.sh" ]
CMD ["apache2-foreground"]
