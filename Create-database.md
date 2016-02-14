# Create database

## Database

```
create database apache;
```

## Table

```
CREATE TABLE IF NOT EXISTS `apache` (
  `ServerName` varchar(128) NOT NULL,
  `DocumentRoot` varchar(256) NOT NULL,
  `ssl` enum('Y', 'N') NOT NULL DEFAULT 'N',
  PRIMARY KEY (`ServerName`)
);
```