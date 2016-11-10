```
# Log into psql with default user and database you already have
➜  Advanced Software Engineering psql -U ianjohnson -d postgres            

postgres=# create database testeventscalendar;

postgres=# create role ase4156;
postgres=# alter role ase4156 with login;
postgres=# alter role ase4156 with password 'dbpass';

postgres=# alter database testeventscalendar owner to ase4156;
```