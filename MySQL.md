# MySQL  
Main database to act as a source system.  

Installation reference: [https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04).  

## Installation (Ubuntu Desktop) 
Install MySQL:  
    `$ sudo apt update`  
    `$ sudo apt install mysql-server`  
Make sure it is running:  
    `$ sudo systemctl start mysql.service`  
Check status of MySQL:
    `$ systemctl status mysql.service`  

## Connect  
Connect with mysql client and root user: 
    `$ sudo mysql`  

> Note! When connected **mysql >** will be prompted. When you see this sign **>** it means that the command must be executed with the mysql CLI client connected.  

## Useful commands  
Version:
    `> select version();`  
Exit:  
    `> exit`  
List all DBs:  
    `> show databases;`  
Switch db:  
    `use <name of db>;`  
List tables:  
    `show tables;`  

## Load Data from file (imdb example)  
I want to work with some data about movies and actors. The best place for that is probably imdb. 
Here is some information about imdb datasets: [https://www.imdb.com/interfaces/](https://www.imdb.com/interfaces/).  
Files can be downloaded here: [https://datasets.imdbws.com/](https://datasets.imdbws.com/).  

> Note! Read the interface documentation. To be able to follow the next steps. The steps here are only examples!   

### Step 1.
Download and extract the files from the links above.  

> Tip! Open the **.tsv** file with LibreOffice to get a preview of the data.  

### Step 2.  
Create a database and table. Inspect the file to see how it looks and name the columns accordingly.  

Create a database:  
    `> CREATE DATABASE imdb;`  
Switch to it:  
    `> USE imdb;`  
See current db:
    `SELECT DATABASE();`  

Create table:  
```
CREATE TABLE people (
    id VARCHAR(255),
    name LONGTEXT,
    birth_year VARCHAR(255),
    death_year VARCHAR(255),
    primary_profession VARCHAR(255),
    known_for_titles VARCHAR(255)
);
```

### Step 3.  
The file you want to read, must be in a directory path that your mysql instance is configured to allow to read from. To get a list of allowed directories:  
    `> SHOW VARIABLES LIKE "secure_file_priv";`  
Example to copy from current diretory to allowed directory path (sudo is needed):  
    `$ sudo cp data.tsv /var/lib/mysql-files/`  
List files in directory:  
    `$ sudo ls --all /var/lib/mysql-files/`  

> Note! Make sure you are using the right database (so easy to miss, even for senior DBAs).  
In mysql cli (IGNORE will ignore error rows.):  
```
LOAD DATA INFILE '/var/lib/mysql-files/data.tsv' IGNORE
INTO TABLE people 
FIELDS TERMINATED BY '\t' 
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;
```  

> Note! \N is treated as a synonym for NULL in MySQL.  

Show warnings:  
    `> show warnings`  

#### Step 3. Tips.
If you want to browse in /var*, and having problem, read this:  
Elevate to super user and change path to the same as the data file (elevated **#**):  
    `$ sudo -i`
> Note! cd is not a program that can work with sudo directly.  

cd home:  
    `# cd`  
cd to right path:  
    `# cd /var/lib/mysql-files`  

### Step 4.  
Make sure data was read:  
    `> select * from people limit 100;`  

 


