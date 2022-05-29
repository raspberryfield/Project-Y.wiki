# Additional Documentation  
Information not directly related to Project-Z is kept in this section. Example of such information can be e.g. how to install software directly on your desktop. The whole idea with Project-Z is that we want to avoid this. But in the making of all these cooperative images, and also troubleshooting, it has often been necessarily to install, run and troubleshoot software locally with no container. Many notes from these processes are kept here. It is fairly common to work like this. Containers are very good but they also adds a layer of abstractions and many times I've found myself thinking "is this error do to the software itself, or related to the fact that I'm running it in a containerized environment? hm....".  

## Index
- [PostgreSQL](./AdditionalDocumentation/PostgreSQL.md)  
- [MySQL](#mysql)  


## MySQL  
Main database to act as a source system.  

### Useful commands  
List all DBs:  
    `show databases;`  
Switch db:  
    `use <name of db>;`  
List tables:  
    `show tables;`  
