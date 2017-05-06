# .htaccess HTTPS conf
'''
SetEnvIf HTTPS On HTTPS=on
SetEnvIf X-Forwarded-Proto https HTTPS=on
'''

# Magento base URL
'''
http://workspace-user.c9users.io:80/
https://workspace-user.c9users.io:443/
'''