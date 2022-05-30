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
How to stop service:  
    `$ sudo systemctl stop mysql.service`

Avoid auto start of service (and later port conflict with docker port binding of port 3306):  
    `$ sudo systemctl disable mysql.service`  
Enable it again (including auto start):  
    `$ sudo systemctl enable mysql.service`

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
> Note! In MySQL create or show schema is synonym with database. [https://dev.mysql.com/doc/refman/8.0/en/create-database.html](https://dev.mysql.com/doc/refman/8.0/en/create-database.html).    


## Load Data from file  
I wanted to create example data with movies (it's something everyone can relate to and easy to sort by different attributes). However, it turns out that it's hard to find simple, easy-to-use free movie data. (Don't even think to use imdb data!). After some digging, I found this post, it really hit me with the long background description: [https://www.kaggle.com/datasets/stephanerappeneau/350-000-movies-from-themoviedborg](https://www.kaggle.com/datasets/stephanerappeneau/350-000-movies-from-themoviedborg).  

### Step 1.
Download and extract the files from the link above.  

> Tip! Open the **.csv** file with LibreOffice or Visuel Studio Code to get a preview of the data.  

### Step 2.  
Create a database and table. Inspect the file to see how it looks and name the columns accordingly.  

Create a database:  
    `> CREATE DATABASE moviedb;`  
Switch to it:  
    `> USE moviedb;`  
See current db:
    `SELECT DATABASE();`  

Create table:  
```
CREATE TABLE movies (
    id INT,
    budget INT,
    genres VARCHAR(255),
    imdb_id VARCHAR(255),
    original_language VARCHAR(255),
    original_title VARCHAR(255),
    overview LONGTEXT,
    popularity VARCHAR(255),
    production_companies VARCHAR(255),
    production_countries VARCHAR(255),
    release_date VARCHAR(255),
    revenue BIGINT,
    runtime VARCHAR(255),
    spoken_languages VARCHAR(255),
    status VARCHAR(255),
    tagline LONGTEXT,
    title VARCHAR(255),
    vote_average FLOAT,
    vote_count INT,
    production_companies_number INT,
    production_countries_number INT,
    spoken_languages_number INT,
    PRIMARY KEY (id)
);
```

### Step 3.  
The file you want to read, must be in a directory path that your mysql instance is configured to allow to read from. To get a list of allowed directories:  
    `> SHOW VARIABLES LIKE "secure_file_priv";`  
Example to copy from current diretory to allowed directory path (sudo is needed):  
    `$ sudo cp AllMoviesDetailsCleaned.csv /var/lib/mysql-files/`  
List files in directory:  
    `$ sudo ls --all /var/lib/mysql-files/`  

> Note! Make sure you are using the right database (so easy to miss, even for senior DBAs).  
In mysql cli (IGNORE will ignore error rows.):  
```
LOAD DATA INFILE '/var/lib/mysql-files/AllMoviesDetailsCleaned.csv' IGNORE
INTO TABLE movies 
FIELDS TERMINATED BY ';' 
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;
```  

> Note! If present in file; '\N' is treated as a synonym for NULL in MySQL.  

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
    `> select * from movies limit 100;`  

### Other scripts to insert data for this example:  
Copy crew data:  
    `$ sudo cp AllMoviesCastingRaw.csv /var/lib/mysql-files/`  

Create table for crew:  
```
CREATE TABLE crew (
    movie_id VARCHAR(255),
    actor1_name VARCHAR(255),
    actor1_gender VARCHAR(255),
    actor2_name VARCHAR(255),
    actor2_gender VARCHAR(255),
    actor3_name VARCHAR(255),
    actor3_gender VARCHAR(255),
    actor4_name VARCHAR(255),
    actor4_gender VARCHAR(255),
    actor5_name VARCHAR(255),
    actor5_gender VARCHAR(255),
    actor_number VARCHAR(255),
    director_name VARCHAR(255),
    director_gender VARCHAR(255),
    director_number VARCHAR(255),
    producer_name VARCHAR(255),
    producer_number VARCHAR(255),
    screeplay_name VARCHAR(255),
    editor_name VARCHAR(255)
);
```  
Read data from file:  
```
LOAD DATA INFILE '/var/lib/mysql-files/AllMoviesCastingRaw.csv' IGNORE
INTO TABLE crew 
FIELDS TERMINATED BY ';' 
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;
```

## Create a Data Dump  
How to backup a database and create a *.sql* file:  
    `$ sudo mysqldump --databases moviedb > moviedb_dump.sql`  
Gzip the file:  
    `$ gzip moviedb_dump.sql`  
The command will create a compressed file with extension *.gz* e.g. `moviedb_dump.sql.gz` and remove the original file.  

Or pipe it:  
    `$ sudo mysqldump --databases moviedb | gzip > moviedb_dump.sql.gz`  

## Restore a Data Dump  
You need to unzip the dump first and then read it. If the dump already contains the create database statements (which it do when creating a dump with the --databases flag), simply use this command:  
    `$ gunzip < moviedb_dump.sql.gz | sudo mysql`  
