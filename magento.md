# Update Pedro Teixeira

Install new module version.

Check 'carriers/pedroteixeira_correios/postmethods' config:

```
SELECT * FROM `core_config_data` WHERE `core_config_data`.`path` = 'carriers/pedroteixeira_correios/postmethods';  
```

If needed update it (or change the config in Admin):

```
UPDATE `core_config_data` SET `value` = '04014,04510' WHERE `core_config_data`.`path` = 'carriers/pedroteixeira_correios/postmethods';
```

**CHECK THE SERVICES IDs FIRST**