FROM php:7.4-apache

# Instala o driver PDO e MySQL para PHP
RUN docker-php-ext-install pdo pdo_mysql

# Habilita o mod_rewrite do Apache
RUN a2enmod rewrite

# Copia os arquivos PHP para o container
COPY src/ /var/www/html/

# Expõe a porta 80 para acesso
EXPOSE 80
