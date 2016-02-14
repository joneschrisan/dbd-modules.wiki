# Example vhost file

```
<VirtualHost *:80>
    ServerName *
    DocumentRoot "/var/www/html"
 
    DBDriver mysql
    DBDParams host=dbhost,user=dbuser,pass=dbpass,dbname=dbname
 
    DBDocRoot "SELECT DocumentRoot FROM apache WHERE ServerName = %s"  HOSTNAME
</VirtualHost>
```