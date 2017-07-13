3  apt-get install aptitude
10  apt-get install libapache2-mod-php
12  apt-get install php-mysql
19  apt-get install mysql-server
21  apt-get install mysql-server
22  apt-get install apache2
25  apt-get install apache2 apache2-dev
27  apt-get install default-libmysqlclient-dev
61  apt-get install libapache2-mod-php5 php-gettext php-pear php-cli php-common php-curl php-dev php-fpm php-gd php-intl php-json php-mcrypt \        
67  apt-get install libapache2-mod-php5 php-gettext php-pear php-cli php-common php-curl php-dev php-fpm php-gd php-intl php-json php-mcrypt php-mysql \      
72  apt-get install libapache2-mod-php5 php-gettext php-pear php-cli php-common php-curl php-dev php-fpm php-gd php-intl php-json php-mcrypt php-mysql php-mysqlnd php-pgsql php-readline php-sqlite php-tidy php-xmlrpc php-xsl
74  apt-get install libapache2-mod-php php-gettext php-pear php-cli php-common php-curl php-dev php-fpm php-gd php-intl php-json php-mcrypt php-mysql php-mysqlnd php-pgsql php-readline php-sqlite php-tidy php-xmlrpc php-xsl
76  apt-get install libapache2-mod-php php-gettext php-pear php-cli php-common php-curl php-dev php-fpm php-gd php-intl php-json php-mcrypt php-mysql php-mysqlnd php-pgsql php-readline php-sqlite3 php-tidy php-xmlrpc php-xsl
78  apt-get install php-dev
109  apt-get install libsslcommon2 libsslcommon2-dev apache2-ssl-dev
112  apt-get install libxml2 libxml2-dev
114  apt-get install libcurl3
117  apt-get install libcurl4-openssl-dev 
119  apt-get install libcurl4-gnutls-dev
123  history |grep apt-get install
124  history |grep "apt-get install"


# Install MySQL and Apache
```
apt-get install mysql-server default-libmysqlclient-dev apache2 apache2-dev
```

# Install PHP 7

**WARNING:** in this tutorial PHP 7 will not be installed but will **not** run on Apache. It is installed only to download library dependencies. If you are willing to run two versions of PHP at the same, you have to run of them as module and the other one as FCGI. 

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
libcurl4-openssl-dev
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
./configure \
--prefix=/usr/local/php-X.X.XX \
--with-apxs2 \
--with-curl \
--enable-fpm \
--with-gd \
--enable-intl \
--with-mcrypt \
--with-mysql \
--enable-mysqlnd \
--with-readline \
--with-tidy \
--with-xmlrpc \
--with-xsl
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

Make sure the Apache module is loaded:
```
a2enmod php5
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
