# Installing

## Linux

### Install apache2-dev

#### Aptitude

```
# apt-get install apache2-dev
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
# a2enmod vhost_dbd
```

Restart apache2

```
# /etc/init.d/apache2 restart
```

*Other distros need explanation*