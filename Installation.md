# Installation  
Everything in this project is still in a state of "we are working on it...".  

A few notes:  
- It has only been tested on Ubuntu desktop.  

The installation process is still somewhat cumbersome, mainly because there are so many components involved. But the trickiest part might be to set up your Ubuntu desktop (dual boot or virtual machine) and get docker running.    

## Prerequisites  
Read the *Docker* section and the *VirtualBox* section in this wiki, it is very important that you get a feeling about what virtualization and containerization are.  

We asume that you have **basic*** knowledge about the following:  
- Virtualization (Docker and VirtualBox)  
- Git  
- Programming (any language)  

## Installation Steps  
Read the *Prerequisites* before you continue.  

1. Install [Docker (Ubuntu)](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository).  
1. Make sure you can run `$ docker` commands without sudo, [link](https://docs.docker.com/engine/install/linux-postinstall/).  
1. Install docker-compose: `$ sudo apt install docker-compose`.  
1. Verify that docker and docker compose are installed:  
    - `$ docker run hello-world`  
    - `$ sudo apt install docker-compose`  
1. Run the script *./create-docker-env.sh --help* in the **/Docker/Env** folder. Read about how to use it and to create your credentials used in the different images.  
1. Add the content in the file **Project-Y/Localhost/hosts** to your desktops local host file **/etc/hosts**. You can use `$ sudo nano /etc/hosts`.  Add this information to the file **/etc/hosts**:  
1. Run the script *Project-Y/Docker/pre-build-project-y.sh*.  
    > Note! You might need to give execution permission to .sh files. `chmod +x <my_bash_file>.sh`  
1. Install tkinter: `$ sudo apt-get install python3-tk`. (tkinter is often included in the standard python library, but not always.)  
1. Run the GUI app: `$ python3 gui.py`   
1. Build each image individually (not thoose marked 'N/A', they can only be run).  
1. Run the post-build script.



add binbash header: #! /bin/bash
add #! /bin/bash

sudo chown -R 5050:5050 /var/lib/docker/volumes/y-compose_project-y-pgadmin

runnign container: docker exec -it <mycontainer> bash  
8e5bb45c1a4b
https://technology.amis.nl/platform/virtualization-and-oracle-vm/ubuntu-vm-virtualbox-increase-size-disk-make-smaller-exports-distribution/
https://help.talend.com/r/en-US/Cloud/remote-engine-gen2-quick-start-guide/configuring-docker-container-dns
nano /etc/resolv.conf


