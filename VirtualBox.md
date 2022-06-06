# VirtualBox (Windows) 
VirtualBox is a virtualization software that allows you to run different OSs on top of another OS. When you do this, your OS where VirutalBox is installed will act as the host. The virtualized OS, running on the host, you will be able to use it with the same experience as any other computer with that OS.  

## Why do we need VirtualBox?  
First, you should know that there are other virtualization software doing the same thing out there (search for hypervisor, that's the common name for this kind of software). VirtualBox is just the hypervisor I tend to use the most.  

Project-Y runs on docker, the GUI and other scripts are mostly written in python. These technologies are cross platform in general. That means that with some effort it should be possible to port Project-Y for Mac and Windows. However, I have VERY LIMITED TIME to work on this hobby project. Therefore, my main focus is to add functionality and bug fixes, not port (which will add more potential bugs). My focus is to make it run on Linux or more precis the Ubuntu distro. Why Linux? This is a open source project, I want the whole stack to be avilable for everyone, including the OS, that's why!  

My recommendation if you want to run Project-Y on Mac or Windows, use a hypervisor and virtualize Ubuntu desktop. And that scenario is what this article is about.  

## Links
- Download: [https://www.virtualbox.org/](https://www.virtualbox.org/).  
- Good tutorial: [How to Use VirtualBox (Beginners Guide)](https://www.youtube.com/watch?v=sB_5fqiysi4).  

## Installation  
1. Following the download link, click on the OS you plan to install VirtualBox on (the host).  
2. Start the downloaded binary, I don't change the default settings.  
3. Default installation path: `C:\Program Files\Oracle\VirtualBox\`.  
4. Note! The installation will temporarily disconnect the network on your machine.  
5. Done!  

## Create a Virtual Machine (VM)  
Now when VirtualBox is installed, we can create our first VM. To start, we need an OS. Let's use Ubuntu desktop. Why? Ease of use and free availability, that's why. (Please buy these guys a cup of coffee.)  
We need the ISO file (ISO files are a standard that are a direct representation of an optical disk, CD, DVD etc.).  

1. Download the Ubuntu Desktop Image ISO file from: [https://ubuntu.com/#download](https://ubuntu.com/#download).  
    > Note! Make sure it is the **Desktop** version you are downloading and not the server version!  
2. In VirtualBox, click *new*. I use the following settings:  
    - Name: Y-Ubuntu  
    - Machine Folder: C:\Hypervisors\VirtualBox VMs  


### Create a VM - Troubleshooting  
Sometime the options of selecting a 64-bit VM in VirtualBox does not appear in the drop down menu. The culprit is often one of these:  

1. In *Turn Windows features on or off* (open it by typing the name after clicking start), disable/uncheck the option *Hyper-V* and restart your PC.  
    > Note! This option will disable Hyper-V, if you are already using it. You should consider which Hypervisor you want to run on your PC. Having multiple installed and running at the same time might cause issues.  

2. You must allow Virtualization. This is done in the BIOS settings. Reboot your computer, go into BIOS settings and search for something called *"Enable Virtualization Technology"*.  
    > Note! Not all CPUs has the capability to virtulize. If in doubt, read more about your CPU on the manufacturers website. Another note, all BIOS menus are different so it is impossible to write exactly were to find the enable virtualization setting.  

