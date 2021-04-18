# Docker

## Index

* [Introduction to Docker](#introduction-to-docker)  
* [Installation of Docker](#installation-of-docker)

## Introduction to Docker

Docker is a virtualization platform. A virtuazi… what? What’s that and why would I need one?

Listen, imagine the following scenario: You have found a cool software and you want to try it out on your laptop. However, the installation guide looks quiet daunting and it says that the software can only run on certain servers etc. You are thinking that it might be possible to run it on your laptop anyway and you give it a try. 

Well, the most possible outcome of this scenario is that you will end up with a software that not works properly. Most likely you will also have a lot of installation files and work folders all over your hard drive. Uninstalling the software can also be hard. And how about safety? Can I be sure that the software I tried to install didn’t contain any malicious code (by intent or accident)? Trust me, working with IT – you want to run a clean ship. 

A better approach to try such a software is to install it in a VM (virtual machine). For that, you need a hypervisor – a software that is able to run other OSs on top of your own. (Example of hypervisors are virtual box, hyper-v and VMware.) You can download the supported OS for the software and run it on the hypervisor. Once you have your VM, you can install the software in it.

VM sounds great, doesn't it? And they are great! However, they have one big draw back: heavy load on the host that is running the hypervisor. Maybe your laptop isn’t that powerful. Or maybe you want to try out several different software at once, that need to interchangeably interact with each other. And on top of that they all need different OS or versions to run properly.  Well, your laptop will probably only be able to run a few VMs simultaneously, it takes a lot of compute to virtualize a whole OS on top of your own.

Now enters Docker! Docker is designed to be a light weighted virtualization platform. A software developer can make it possible to make his or hers software to be able to run inside something called a docker container, such a software is called a docker image. A docker image runs inside of containers (virtual environments) on the docker platform.  A docker image only contains the minimum dependencies a software needs to be able to run. These containers behave very much like services or daemons. With docker you are only virtualizing the run-time, not a whole OS. This light weightiness opens up the possibility to try out many different flavor of software at once, even on a laptop.

There are much more to tell about Docker but I hope this was an informative example. 

These are a few the scenarios where I find Docker VERY useful:

- I’m developing software that has dependencies to other types of software. The dependent software can be run in docker, which makes it possible for full local development and testing (the example above).
- I want to try out software in a secure environment so I don’t mess things up on my local computer (local host).
- I want to easily move or deploy my software on different platforms, then I make a docker image of my program so that is possible (containerized software).

Back to [Index](#index)  

## Installation of Docker

Follow the official installation guide from Docker:  
[https://docs.docker.com/engine/install/](https://docs.docker.com/engine/install/)  

Link to installation on ubuntu:  
[https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)

Verify the installation by running the **hello-world** image:  
    `$ sudo docker run hello-world`

If you get the message *‘Hello from Docker!’* in your terminal, you are ready to go!

After the installation of Docker, I strongly recommend you to look at the optional post-installation tips from Docker:  
[https://docs.docker.com/engine/install/linux-postinstall/](#https://docs.docker.com/engine/install/linux-postinstall/)  

For your convenience, you should make the proper configuration so you don’t need to type `sudo` for every docker command.  

Back to [Index](#index)