# Install MySQL and Apache
```
apt-get install mysql-server default-libmysqlclient-dev apache2 apache2-dev
```

# Install PHP 7

**WARNING:** in this tutorial PHP 7 will be installed but will **not** run on Apache. It is installed only to download library dependencies. If you are willing to run two versions of PHP at the same time, you have to run of them as module and the other one as FCGI. Also, check out [https://github.com/phpbrew/phpbrew](https://github.com/phpbrew/phpbrew)

```
apt-get install \
libapache2-mod-php \
php-gettext \
php-pear \
php-cli \
php-common \
php-curl \
php-dev \
php-fpm \
php-gd \
php-intl \
php-json \
php-mcrypt \
php-mysql \
php-mysqlnd \
php-readline \
php-sqlite3 \
php-tidy \
php-xmlrpc \
php-xsl
```
# Install extra packages and dev headers
```
apt-get install \
libpng-dev \
libmcrypt-dev \
libreadline-dev \
libtidy-dev \
libxslt1-dev \
libsslcommon2 \
libsslcommon2-dev \
apache2-ssl-dev \
libxml2 \
libxml2-dev \
libcurl4-openssl-dev \
pkg-config \
libssl-dev \
libjpeg-dev \
libpng-dev
```

# Curl fix

Curl changed its place, so it is necessary to create a symbolic link

```
cd /usr/local/include

ln -s /usr/include/x86_64-linux-gnu/curl curl
```

# Compile PHP (5.X)

Download PHP source code:

[http://php.net/downloads.php](http://php.net/downloads.php)

Extract the package, `cd` to the extracted folder, and configure it:

```
export CFLAGS=-O2

./configure \
--prefix=/usr/local/php-5.5.38 \
--with-apxs2 \
--with-curl \
--enable-fpm \
--with-gd \
--enable-intl \
--with-mcrypt \
--with-mysql \
--with-pdo-mysql \
--with-mysqli \
--enable-mbstring \
--enable-mysqlnd \
--with-readline \
--with-tidy \
--with-xmlrpc \
--with-xsl \
--enable-calendar \
--enable-exif \
--enable-ftp \
--with-gettext \
--with-iconv-dir \
--enable-intl \
--with-openssl \
--with-libxml-dir \
--enable-pcntl \
--with-pcre-dir \
--enable-shmop \
--enable-sockets \
--enable-sysvmsg \
--enable-sysvsem \
--enable-sysvshm \
--enable-wddx \
--with-xsl \
--enable-zip \
--with-zlib \
--with-png-dir \
--with-jpeg-dir
```

Compile it:
```
make
```

Disable Apache PHP 7 module:
```
a2dismod php7.0
```

Install compiled PHP
```
make install
```

Copy `php.ini` file:
```
cp php.ini-production /usr/local/php-5.5.38/lib/php.ini
```

Make sure the Apache module is loaded:
```
a2enmod php5
```

Enable rewrite:
```
a2enmod rewrite
```

Edit Apache module config `/etc/apache2/mods-enabled/php5.load`: 
```
LoadModule php5_module        /usr/lib/apache2/modules/libphp5.so

#
# Cause the PHP interpreter handle files with a .php extension.
#
<Files *.php>
SetOutputFilter PHP
SetInputFilter PHP
LimitRequestBody 9524288
</Files>
AddType application/x-httpd-php .php
AddType application/x-httpd-php-source .phps

#
# Add index.php to the list of files that will be served as directory
# indexes.
#
DirectoryIndex index.php
```

Restart Apache:
```
systemctl restart apache2
```

Test it out!

If you are running Magento, use:
[https://github.com/netz98/n98-magerun](https://github.com/netz98/n98-magerun)

And run 

```
/usr/local/php-5.5.38/bin/php n98-magerun.phar sys:check
```