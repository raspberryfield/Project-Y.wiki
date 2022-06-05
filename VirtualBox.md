# VirtualBox  
VirtualBox is a virtualization software that allows you to run different OSs on top of another OS. When you do this, your OS where VirutalBox is installed will act as the host. The virtualized OS, running on the host, you will be able to use it with the same experience as any other computer with that OS.  

## Why do we need VirtualBox?  
First, you should know that there are other virtualization software doing the same thing out there (search for hypervisor, that's the common name for this kind of software). VirtualBox is just the hypervisor I tend to use the most.  

Project-Y runs on docker, the GUI and other scripts are mostly written in python. These technologies are cross platform in general. That means that with some effort it should be possible to port Project-Y for Mac and Windows. However, I have VERY LIMITED TIME to work on this hobby project. Therefore, my main focus is to add functionality and bug fixes, not port (which will add more potential bugs). My focus is to make it run on Linux or more precis the Ubuntu distro. Why Linux? This is a open source project, I want the whole stack to be avilable for everyone, including the OS, that's why!  

My recommendation if you want to run Project-Y on Mac or Windows, use a hypervisor and virtualize Ubuntu desktop. And that scenario is what this article is about.  

## Links
- Download: [https://www.virtualbox.org/](https://www.virtualbox.org/).  
- Good tutorial: [https://www.youtube.com/watch?v=sB_5fqiysi4](https://www.youtube.com/watch?v=sB_5fqiysi4).  

## Installation  
1. Following the download link, click on the OS you plan to install VirtualBox on (the host).  
2. Start the downloaded binary, I don't change the default settings.  
3. Default installation path: `C:\Program Files\Oracle\VirtualBox\`.  
4. Note! The installation will temporarily disconnect the network on your machine.  
5. Done!  

