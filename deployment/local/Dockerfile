FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    apache2 \
    libapache2-mod-php8.3 \
    php8.3 \
    php8.3-cli \
    php8.3-common \
    php8.3-mysql \
    php8.3-xml \
    php8.3-curl \
    php8.3-mbstring \
    php8.3-zip \
    php8.3-gd \
    php8.3-xsl \
    php8.3-imagick \
    php8.3-soap \
    php8.3-ldap \
    php8.3-intl \
    composer \
    git \
    curl \
    ca-certificates \
    zip \
    unzip \
    maven \
    ffmpeg \
    ghostscript \
    imagemagick \
    && rm -rf /var/lib/apt/lists/*

# Install Node.js 22
RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
    && apt-get update \
    && apt-get install -y nodejs \
    && rm -rf /var/lib/apt/lists/*

# Apache setup
RUN a2enmod rewrite

RUN printf '%s\n' \
    '<VirtualHost *:80>' \
    '    ServerName localhost' \
    '    DocumentRoot /var/www/ilias/public/' \
    '    <Directory /var/www/ilias/>' \
    '        Options +FollowSymLinks -Indexes' \
    '        AllowOverride All' \
    '        Require all granted' \
    '    </Directory>' \
    '    ErrorLog ${APACHE_LOG_DIR}/error.log' \
    '    CustomLog ${APACHE_LOG_DIR}/access.log combined' \
    '</VirtualHost>' \
    > /etc/apache2/sites-available/000-default.conf

# PHP settings for ILIAS / FAUstairs
RUN printf '%s\n' \
    'max_execution_time = 600' \
    'memory_limit = 512M' \
    'post_max_size = 256M' \
    'upload_max_filesize = 256M' \
    'max_input_vars = 10000' \
    'session.gc_probability = 1' \
    'session.gc_divisor = 100' \
    'session.gc_maxlifetime = 14400' \
    'session.cookie_httponly = On' \
    'allow_url_fopen = 1' \
    'date.timezone = Europe/Berlin' \
    > /etc/php/8.3/apache2/conf.d/99-faustairs.ini \
    && cp /etc/php/8.3/apache2/conf.d/99-faustairs.ini \
          /etc/php/8.3/cli/conf.d/99-faustairs.ini

RUN mkdir -p \
    /var/www/files \
    /var/www/logs \
    /var/www/config \
    /var/www/.npm

WORKDIR /var/www/ilias

CMD ["apachectl", "-D", "FOREGROUND"]
