# Cheat Sheets

## Index
- [Linux Command Line](#linux-command-line)
    - [Bash shortcuts](#bash-shortcuts)  
    - [Directories and Files](#directories-and-files)  
- [Git](#git)
    - [Observe your Repository](#observe-your-repository)
- [Docker](#docker)
    - [Network](#network)  
- [Docker Compose](#docker-compose)  

## Linux Command Line

### Bash Shortcuts
Cancel/stop program:  
    `$ Ctrl+c`  
Wonder how a command works? use **help**:  
    `$ help set` - echos usages about **set**  

### Directories and Files  
- `$ ls ` List files (`$ ls [-option]` e.g. `$ ls -al`)  
    - `-a` List all files, including **hidden**.
    - `-l` Long list (permission info etc.)  
- `$ chown --help` About *chown*, change owner and/or group of file(s).  
    - `$ chown [OPTION] USER[:GROUP] FILE(s)`  
- `$ chmod --help` Change mode (permission) of file(s).  
    - `$ chmod +w <file>` e.g. `$chmod +w my-file.md` makes *my-file.md* **writeable**.  
    - `$ chmod -w <file>` e.g. `$chmod -w my-file.md` makes *my-file.md* **un-writeable**.  
- `$ mv --help` About how to move files and folders.  
    - `$ mv source/path/file dest/path/file` e.g. `$ mv my_file.txt Desktop/` move file *my_file.txt* in current working directory to the **Desktop** folder.  

### Desktop  
Open terminal:  
    `Ctrl+Alt+T`  

Back to [Index](#index) 

## Git
Based on git cheat sheet from Atlassian and Rebellab.

### Observe your Repository
List new, deleted or modified files, not yet committed:  
    `$ git status`
  
Back to [Index](#index)  

## Docker

### Status  
Show status running containers (same as *docker container ls*):  
    `$ docker ps` ps - process status.  
Show status all containers:  
    `$ docker ps --all`  
Stop container:  
    `$ docker stop [name conatiner]`    

### Container  
List running containers:  
    `$ docker container ls`  
List all containers:  
    `$ docker container ls --all`  
Start/Stop container:  
    `$ docker [start][stop] [CONTAINER ID][CONTAINER NAME]`  
Remove container by ID or Name:  
    `$ docker container rm [CONTAINER ID][CONTAINER NAME]`  
Remove ALL containers:  
    `$ docker rm -f $(docker ps -a -q)`  

### Image  
List images:  
    `$ docker image ls`  
    `$ docker image ls --all`     
    `$ docker images`  
Remove images by ID or Name:  
    `$ docker image rm [IMAGE ID][NAME]`  
Remove all images:  
    `$ docker rmi -f $(docker images -a -q)`  
> Note! Remove the containers before you remove the images.  

Dangling images are images that are no longer in use because a new one has been built. If you list images and see images with the name **<none>** they are probably dangling images (could be exceptions with intermediate builds, something like that).  
List dangling images:  
    `$ docker images -f dangling=true`  
Remove dangling images:  
    `$ docker rmi $(docker images -f dangling=true -q)`  

### Volume  
List volumes:  
    `$ docker volume ls`  
Remove volume:  
    `$ docker volume rm <Volume Name>`  
Remove ALL volumes:  
    `$ docker volume rm $(docker volume ls -q)`  
If volume was create by docker-compose, you might need to explicity run the docker-compose down command for volumes:  
    `$ docker-compose -f <compose_file.yaml> down --volumes`  

### Purge
There are built in commands to purge, clean up, your docker instance.

Clean up any resources — images, containers, volumes, and networks — that are dangling (not associated with a container):  
    `$ docker system prune`  
To additionally remove any stopped containers and all unused images (not just dangling images), add the -a flag to the command:  
    `$ docker system prune -a`  

Read more here: [https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes](https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes) [2021-08-11]. 

### Network
List networks in docker:  
    `$ docker network ls`  

Inspect which containers that are connected to a network in docker:  
    `$ docker inspect <name of docker network>`  

Create network:  
    `$ docker network create -d bridge <name of network e.g. y-net >`  

Inspect network of container by name:  
    `$ docker inspect <container name> -f "{{json .NetworkSettings.Networks }}"`  

Back to [Index](#index) 

## Docker Compose

### Status  
Get version:  
    `$ docker-compose --version`  

Back to [Index](#index) 