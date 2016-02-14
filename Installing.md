# Installing

## Linux

### Install apache2-dev, apr-util1 and dbd_mysql

#### Aptitude

```
# apt-get install apache2-dev
# apt-get install libaprutil1
# apt-get install libaprutil1-dbd-mysql
```

#### Yum

*To Do*

### Add module

#### Compile module

```
# apxs -c mod_vhost_dbd.c
# apxs -i mod_vhost_dbd.la
```

#### Add loader (Debian)

Copy *vhost_dbd.load* to ```/etc/apache2/mods-available/```

```
# cp -v vhost_dbd.load /etc/apache2/mods-available/
```

Enable module

```
# a2enmod dbd
# a2enmod vhost_dbd
```

Restart apache2

```
# /etc/init.d/apache2 restart
```

*Other distros need explanation*