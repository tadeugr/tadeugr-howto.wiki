# .htaccess HTTPS conf

`SetEnvIf HTTPS On HTTPS=on`

`SetEnvIf X-Forwarded-Proto https HTTPS=on`


# Magento base URL

`update core_config_data set value = 'http://workspace-user.c9users.io:80/' where path = 'web/unsecure/base_url';`

`update core_config_data set value = 'https://workspace-user.c9users.io:443/' where path = 'web/secure/base_url';`
