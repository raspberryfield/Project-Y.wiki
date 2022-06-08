# Installation  
Everything in this project is still in a state of "we are working on it...".  

A few notes:  
- It has only been tested on Ubuntu desktop.  
- Only seamlessly supports the following softwares:  
    - PostgreSQL  
    - Pgadmin  

The installation process is still somewhat cumbersome and something I hope to be able to address in the near future.  

## Prerequisites  
Read the *Docker* section and the *VirtualBox* in this wiki, it is very important that you get a feeling about what docker or containerization are.  

We asume that you have **basic*** knowledge about the following:  
- Virtualization (Docker and VirtualBox)  
- Git  
- Programming (any language)  

## Installation Steps  
Read the *Prerequisites* before you continue.  

> Note! Only Ubuntu has been tested.   

1. Install [Docker (Ubuntu)](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository).  
1. Make sure you can run `$ docker` commands without sudo, [link](https://docs.docker.com/engine/install/linux-postinstall/).  
1. Install docker-compose: `$ sudo apt install docker-compose`.  
1. Verify that docker and docker compose are installed:  
    - `$ docker run hello-world`  
    - `$ sudo apt install docker-compose`  
1. Clone or Download the git repo **Project-Y**.  
1. Run the script *./create-docker-env.sh --help* in the **/Docker/Env** folder. Read about how to use it and to create your credentials used in the different images.  
1. In *Project-Y/Localhost/hosts* append that data to your local hosts file */etc/hosts*, you can use `$ sudo nano /etc/hosts`.  Add this information to the file **/etc/hosts**:  
1. Run the script *Project-Y/Docker/pre-build-project-y.sh*.  
1. Install tkinter: `$ sudo apt-get install python3-tk`.  
1. Run the GUI app: `$ python3 gui.py`  

1. Run the post-build script.

1. Run the build script located in the **Docker** folder: `$ ./build-project-z-images.sh`.  
1. Run Docker Compose file: `$ docker-compose -f project-z-compose.yaml up -d `.  
1. If everything works, you can now browse e.g. *pgadmin.local*  to open Pgadmin (IDE for postgres db).  

