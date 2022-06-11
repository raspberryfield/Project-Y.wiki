# Installation  
Everything in this project is still in a state of "we are working on it...".  

A few notes:  
- It has only been tested on Ubuntu desktop.  

The installation process is still somewhat cumbersome, mainly because there are so many components involved. But the trickiest part might be to set up your Ubuntu desktop (dual boot or virtual machine) and get docker running.    

## Prerequisites  
Read the *Docker* section and the *VirtualBox* section in this wiki, it is very important that you get a feeling about what virtualization and containerization are.  

We asume that you have **basic*** knowledge about the following:  
- Git  
- Programming (any language)  

## Installation Steps  
Read the *Prerequisites* before you continue.  

> Tip! Additional information about the different components and steps can be found in a readme.md file in each subfolder.  

1. Set up a Ubuntu desktop. 
    > Tip! If you are not using Ubuntu or similar Linux desktop distro, you can run it in a VM, reed the **VirtualBox** page.  
1. Install **Docker**.  
1. Clone or Download the git repo **Project-Z**.  
1. Run the script *./create-docker-env.sh* in the **/Docker/Env** folder, to create your credentials used in the different images.  
1. Add the content in the file **Project-Y/Localhost/hosts** to your desktops local host file **/etc/hosts**.  

1. Run the build script located in the **Docker** folder: `$ ./build-project-z-images.sh`.  
1. Run Docker Compose file: `$ docker-compose -f project-z-compose.yaml up -d `.  
1. If everything works, you can now browse e.g. *pgadmin.local*  to open Pgadmin (IDE for postgres db).  

