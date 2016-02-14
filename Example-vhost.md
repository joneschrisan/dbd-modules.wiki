# Example vhost file

```
<VirtualHost *:80>
    ServerName *
    DocumentRoot "/var/www/html"
 
    DBDriver mysql
    DBDParams host=localhost,user=my_non_root_user,pass=my_password,dbname=apache
 
    DBDocRoot "SELECT DocumentRoot FROM apache WHERE ServerName = %s AND ssl = 'N'"  HOSTNAME
</VirtualHost>
```

It is best to use a non root user with only read access to the single table for this to improve security.