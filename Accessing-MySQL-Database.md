# Accessing the Underlying MySQL Database #

## Online MySQL Documentation ##
https://dev.mysql.com/doc/

## Logging into the MySQL command line interface ##
* Login to lims VM as root.
* Login to the MySQL database as root:

```
#!console

# mysql -u root -p
```
## Common Database Tasks ##
### Show version: ###

```
#!console

> select version();
+-----------------+
| version()       |
+-----------------+
| 10.0.20-MariaDB |
+-----------------+
1 row in set (0.01 sec)
```
### Show databases: ###

```
#!console

> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| lims               |
| lims031216p2       |
| lims031216p4       |
| limstest           |
| mysql              |
| performance_schema |
| production         |
| sales              |
| test               |
| workshop           |
+--------------------+
11 rows in set (0.02 sec)
```

### Use a database: ###
```
#!console
> use <dbname>;
```
### Show database tables: ###
```
#!console
> show tables; 
```
### Describe a database table: ###
```
#!console
> describe <tablename>; 
```
### Select matching fields from records: ###
```
#!console
> select <fieldname> from <tablename> where <fieldname> like 'string'; 
> select id from protocol where id like 'acetone_extraction_media';
# Use a '%' in the string as a wildcard.
```
### Delete certain records with matching fields: ###
```
#!console
> delete from <tablename> where <fieldname> = 'string';
> delete from tag_type_scope where protocol_id = 'acetone_extraction_media';
> delete from protocol where id = 'acetone_extraction_media';
```
## Uncommon Administrative Tasks ##
### Create a dumpfile for a database ###
```
#!console
# mysqldump -u root -p <dbname> > <dumpfilename> 
```
### Reload database from a dump ###
mysql command line interface.
Delete the database:
```
#!console
> drop database <dbname>; 
```
Create new database:
```
#!console
> create database <dbname>; 
```
Exit the mysql command line interface:
```
#!console
> quit
```
Load from a dump:
```
#!console
# mysql -u root -p -D<dbname> < <dumpfilename> 
```
# Removing unused parent protocol #
### Show protocol records: ###
```
#!console
> select id from protocol; 
```
### Select the offending parent protocol: ###
```
#!console
> select id from protocol where id like '<parent_protocol_idname>';
```
### See if the offending parent protocol has tag type scopes: ###
```
#!console
> select id,protocol_id from tag_type_scope where protocol_id like '<parent_protocol_idname>';
```
### Delete offending tag type scopes: ###
```
#!console
> delete from tag_type_scope where protocol_id = '<parent_protocol_idname>';
```
### Delete offending parent protocol: ###
```
#!console
> delete from protocol where id = '<parent_protocol_idname>';
```