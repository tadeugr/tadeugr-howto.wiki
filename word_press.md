# Change URL

Edit wp-config.php
```php
define('WP_HOME','https://URL/PATH');
define('WP_SITEURL','https://URL/PATH');
```

Edit current theme functions.php
```php
update_option( 'siteurl', 'https://URL/PATH' );
update_option( 'home', 'https://URL/PATH' );
```

Edit .htaccess
```bash
# BEGIN WordPress
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /PATH
RewriteRule ^index\.php$ - [L]
RewriteRule ^sucesso/?$ /wp-login.php [QSA,L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /PATH/index.php [L]
</IfModule>

# END WordPress
```