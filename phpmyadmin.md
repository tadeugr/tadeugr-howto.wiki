# Export large databases

* Select your database;
* Click on Export tab;
* Select Custom export method;
* UNCHECK all "Data" column; 
* Click on Go, save the file;
* Do the same thing unchecking "Structure" column;

Then edit the "data" exported file and include the following configuration:

```
SET @@foreign_key_checks = 0;
```

* Restore the "Structure" file;
* Restore the "Data" file;