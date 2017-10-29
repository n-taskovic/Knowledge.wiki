### Note
In order to perform these operations one has to connect to the database with the user who has enough privileges to create user, database and tables. That user is usually **postgres**.

### Create User
Each application needs a database user which it will use authenticate when connecting to the database. The only privilege that this user needs is to login.

``` sql
CREATE USER my_app WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  NOCREATEDB
  NOCREATEROLE
  NOREPLICATION
  PASSWORD 'my_app_pass';
```

### Create Database
Database owner will be the user we just created. This way user gets appropriate privileges on the newly created database.

``` sql
CREATE DATABASE my_app_db WITH
    OWNER = my_app
    ENCODING = 'UTF8';
```

### Create Tables
Here we create a two simple tables in order to demonstrate how it is done. Default table owner is the user that created it. Since we want the **my_app** user to be the owner we need to alter the table's owner.

``` sql
CREATE TABLE public.Table1 (
	id SERIAL PRIMARY KEY,
	field1 VARCHAR(32) UNIQUE NOT NULL,
	field2 VARCHAR(32) NULL,
	created_on TIMESTAMP NOT NULL
);

ALTER TABLE public.Table1
    OWNER to my_app;

CREATE TABLE public.Table2 (
	id SERIAL PRIMARY KEY,
	table1_id INTEGER NOT NULL REFERENCES public.Table1(id),
	field1 VARCHAR(64) UNIQUE NOT NULL,
	field2 VARCHAR(256) NOT NULL,
	field3 VARCHAR(1024) NULL,
	created_on TIMESTAMP NOT NULL
);

ALTER TABLE public.Table2
    OWNER to my_app;
```