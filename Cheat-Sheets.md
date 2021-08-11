# Cheat Sheets

## Index
- [Linux Command Line](#linux-command-line)
    - [Bash shortcuts](#bash-shortcuts)  
    - [Directories and Files](#directories-and-files)  
- [Git](#git)
    - [Observe your Repository](#observe-your-repository)
- [Docker](#docker)
    - [Network](#network)

## Linux Command Line

### Bash Shortcuts
Cancel/stop program:  
    `$ Ctrl+c`

### Directories and Files  
- `$ ls ` List files (`$ ls [-option]` e.g. `$ ls -al`)  
    - `-a` List all files, including **hidden**.
    - `-l` Long list (permission info etc.)  
- `$ chown --help` About *chown*, change owner and/or group of file(s).  
    - `$ chown [OPTION] USER[:GROUP] FILE(s)`  
- `$ chmod --help` Change mode (permission) of file(s).  
    - `$ chmod +w <file>` e.g. `$chmod +w my-file.md` makes *my-file.md* **writeable**.  
    - `$ chmod -w <file>` e.g. `$chmod -w my-file.md` makes *my-file.md* **un-writeable**. 
Back to [Index](#index) 

## Git
Based on git cheat sheet from Atlassian and Rebellab.

### Observe your Repository
List new, deleted or modified files, not yet committed:  
    `$ git status`
  
Back to [Index](#index)  

## Docker

### Container  
List running containers:  
    `$ docker container ls`  
List all containers:  
    `$ docker container ls --all`  
Remove container by ID or Name:  
    `$ docker container rm [CONTAINER ID][CONTAINER NAME]`  
Remove ALL containers:  
    `docker rm -f $(docker ps -a -q)`  


### Network
List networks in docker:  
    `$ docker network ls`  

Inspect which containers that are connected to a network in docker:  
    `$ docker inspect <name of docker network>`  

Back to [Index](#index) 