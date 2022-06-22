# Postgres  
Main database for this project.  

All clients mentioned here comes with the postgres installation.  

## Installation PostgreSQL (Ubuntu Desktop) 
Install postgres:  
    `$ sudo apt update`  
    `$ sudo apt-get install postgres postgresql-contrib`  
(*postgresql-contrib* has some additional features.)  

Get details about installed package:  
    `$ apt show postgresql`  

List services:  
    `$ service --status-all`  
If **postgres** is in the list, it is installed. **[+]** means that the service is running.

About the *postgres* account:  
> "Upon installation, Postgres is set up to use peer authentication, meaning that it associates Postgres roles with a matching Unix/Linux system account. If a role exists within Postgres, a Unix/Linux username with the same name is able to sign in as that role. The installation procedure created a user account called postgres that is associated with the default Postgres role."  

ref. [https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-20-04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-20-04)  

This postgres account can be used in two ways to interact with postgres.  

## Installation psql (CLI tool PostgreSQL)  
psql is a CLI tool to interact with postgres instances. It is included in the postgres installation.

If you want to install **psql** without **postgres**, you can run this command:  
    `$ sudo apt-get install -y postgresql-client`  

Get the version of psql:  
    `$ psql --version`  

About WARNING Major version:  
    `psql (12.9 (Ubuntu 12.9-0ubuntu0.20.04.1), server 14.2 (Debian 14.2-1.pgdg110+1))
WARNING: psql major version 12, server major version 14.
         Some psql features might not work.
`  
A warning like this is most likely that the latest version provided by e.g. your host apt, is not the same as the latest version provided by the official docker image. Sticking to the latest version that are provided, a missmatch like this should be fine.  

## Connect to the postgres instance  
**#** means that you are using a PostgreSQL interactive terminal with psql, (described in the connect section). 

### Method 1. Switch to postgres account:  
Switch to postgres user:  
    `$ sudo -i -u postgres`  
This command lets you run a shell with root previligies for the postgres user. Use `exit` to exit the shell. You can use the command `$ whoami` to see which user you are actually using.  

> Note! The user *postgres* is a special *locked* user. You cannot use it to log in or e.g. write permission outside its default paths. Good advice is to leave this account "as is".  

Use psql (postgres CLI) to interact with postgres:  
    `$ psql`  
Use `# \q` to exit psql.  

With this method, note which default working directory you get:  
    `$ pwd`  
(print working directory).. 
When you are using commands in this guide with this method, you should work with files in this dircetory.  

### Method 2. Use psql directly  
Open a postgres prompt with psql from your current account:  
    `$ sudo -u postgres psql`  
Use `# \q` to exit psql.  

### List Databases  
List databases:  
    `# \l`  
A few words about the default databases:  
- **postgres** - is the default database (You should create your own and switch to it).  
- **template1** - is a skeleton database that is used as e.g. a tempale to creating other databases, you might want to modified this one for advanced options.  
- **template0** - is also a template database but should be left untouched so you always have a pure default template.  

## Sample Data
A database is nothing without data. Here are some pointers how to populate a postgres database.  

### Manually Create Data
Create a database 'my_db':  
    `# CREATE DATABASE my_db;`  

Connect to newly created db:  
    `# \c my_db;`  

Create a table:  
```
CREATE TABLE names (
	id serial PRIMARY KEY,
	name VARCHAR (255)
);
```  
Insert values:  
```
INSERT INTO names (name)
VALUES
    ('Fred')
    ,('Anna')
    ,('Maria')
    ,('Mishka')
;
```  
See Inserted values:  
    `# SELECT * FROM names;`  

If you want to delete the dabase (drop in db language):  
    `# DROP DATABASE my_db;`  

### Restore a Backup File
You can create a database from a backup file (restore).  

> Note! All examples are using *Method 1* to connect as described in the connect section.  

When creating a database from a backup or dump file, one must first create an empty database:  
    `createdb -T template0 newdb`
The *createdb* client is used for that.  

Now it is possible to read data into the newly created db:  
    `$ pg_restore -d newdb dvdrental.tar`  
*pg_restore* is the client is use here. -d [db name] means connect directly to the database.  

> Note! If you have a data dump that is created as an sql file with *.sql** extension, you must use the **psql** client instead of **pg_restore**:  
> `$ psql newdb < newdb_bak.sql` 
> And if the sql script has a create and connect to database statement in it, it will create that database and not the one you specified in the psql command (in such a case it does not matter wich db you are using in the psql command).  

> The **dvdrental.tar** file is from: [https://www.postgresqltutorial.com/postgresql-sample-database/](https://www.postgresqltutorial.com/postgresql-sample-database/). The file is included in Project-Z in the Z-Postgres folder.  

### Create a Backup File  
Use the **pq_dump** client to create a backup sql script file:  
    `$ pg_dump --create newdb > newdb_bak.sql`  
Without the **---create** flag, the default script does not create the database itself, it is often convenient to have it included.  

Exit the *postgres shell*:  
    `$ exit`  

If you are unsure were the script was created, you can use find:  
    `$ sudo find / -name newdb_bak.sql`  

Move the file to a more convenient folder:  
    `sudo mv /var/lib/postgresql/newdb_bak.sql /home/fred/Documents/`  

Use an editor of your choice to look at the file and get a feeling about how it works.  

Back to [Index](Additional-Documentation#index)  
