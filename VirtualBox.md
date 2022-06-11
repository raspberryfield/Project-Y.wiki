# VirtualBox (Windows) 
VirtualBox is a virtualization software that allows you to run different OSs on top of another OS. When you do this, your OS where VirutalBox is installed will act as the host. The virtualized OS, running on the host, you will be able to use it with the same experience as any other computer with that OS.  

> Note! If you don't have the options as suggested in this guide, see the troubleshooting section.  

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
    - Type: Linux  
    - Version: Ubuntu(64bit)  
3. VirtualBox - Memory Size  
    - Depending on which module you are running in Project-Y, it can be memory intense or very lean. It's up to you to see what works best for you.  
    - Rule of thumb, never allocate more than half of your hosts memory capability.  
4. VirtualBox - Disks  
    - Choose: *create a virtual hard disk now*.  
    - Next step, use **VDI**, *VirtualBox Disk Image*.  
    - Next step, choose *Dynamical allocated*, (the file that will be the virtual disk, will grow dynamically when needed).  
    - Next step, use default file location and set size to 20GB (However, I think 10GB default will do just fine.)  
5. Create  
    - Done! You should now see a VM on the right pane in VirtualBox  
6. Add ISO file  
    - Move the downloaded file to the same location as your VM (not needed but convenient).  
    - Settings-> Storage-> Controller:IDE-> Empty-> Optical Drive: [select the disk icon]-> *Choose Virtual Optical Disk File...*-> ADD->  Choose the iso file you previously downloaded.  

## Fine Tune your VM  
1. Add CPU cores to your VM.  
    - Open settings-> System-> Processor-> [Drag slider to use half of your hosts CPU core availability.]  
2. Increase display performance:  
    - Settings-> Display -> [Drag slider to max for video memory]  
    - Settings-> Display -> [Check box *3D acceleration*]  
3. Create a Share between the host and the VM  
    - Create a folder on your PC that you want to share (I have a folder named *Share* in the same path as the VM).  
    - Settings-> Shared Folders-> [click on the folder icon with a green plus sign]-> Folder Path-> Other-> [Choose you Share folder].
    - In the same step as above, assign a drive letter e.g. *G:* as mount point. The folder will be presented as a drive to the VM (might not work for Linux distros).  
    - Check Auto mount and make permanent.  

## Start and Install Ubuntu  
A few notes while installing Ubuntu:  
1. Click on **Start** in VirtualBox.  
2. Installation of Ubuntu :  
    - Choose *Normal Installation*.  
    - Choose *Download Updates*.  
    - Next step, choose *Erase disk and install Ubuntu*.  
3. User settings of Ubuntu:  
    - Your name/username (choose the same name)  
    - Computer name: e.g. 'y-ubuntu-vm01'  
    - Will show up in terminal as `<name>@<computer name>:/home$`.
    - Just follow the installation and restart when asked to.  
    - Done!  

## Running Out of Disk  
If you run out of disk in your VM during any execution, the VM might go into a state when it cannot be used or rebooted. If this happens:  
1. Force a shutdown of the VM.  
1. In VirtualBox via the GUI, increase size of the virtual disk.  
> NOTE! Just because the virtual disk has enough disk space now, it can't be detected by the VM. You need to allocate the unallocated free space from within the VM. But the VM can't be started because it is out of disk... See next steps how to solve this.  
1. Attach the .iso file with the OS (Ubuntu desktop) you used earlier, and mark it as Live CD.
1. Start the VM and choose to boot from the attached disk, this time choose to **TRY** Ubuntu, NOT install. I repeat, do not install!  
1. From the live booted OS, use an applicaten called gparted to allocate the unallocated free disk space on the attached disk.  
1. Thanks to this, it is now possible to boot your VM as normal with the previous settings and the disk will be detected with more space available.  

> Tip! See this link for more detailed how-to: [https://technology.amis.nl/platform/virtualization-and-oracle-vm/ubuntu-vm-virtualbox-increase-size-disk-make-smaller-exports-distribution/](https://technology.amis.nl/platform/virtualization-and-oracle-vm/ubuntu-vm-virtualbox-increase-size-disk-make-smaller-exports-distribution/).  

## Tips when using Ubuntu in VirtualBox  

### Host key (or just Host)
To avoid conflicts between VirtualBox short commands and the VMs commands, the **right ctrl** button has a special purpose. It can't be used in the VM, it is dedicated for short commands for VirtualBox.   

Some common commands:  
    - Host + f - Full screen mode. (make sure **View: Auto resize guest display** is checked.)

### Copy and Paste between Host and VM
Enable copy and paste between host and VM:  
    - Settings: General-> Advanced-> Shared Clipboard-> [Bidirectional]  

### Shutting down  
There are two ways of shutting down your VM:  
1. Fro the VM itself, just shut it down as normal.  
2. From the VirtualBox Manager, always use the option *send shutdown signal*, this is safe. If you use the other option, it is emulating that somone would unplug the cable from the computer.  

## Troubleshooting
### Create a VM - Troubleshooting  
Sometime the options of selecting a 64-bit VM in VirtualBox does not appear in the drop down menu. The culprit is often one of these:  

1. In *Turn Windows features on or off* (open it by typing the name after clicking start), disable/uncheck the option *Hyper-V* and restart your PC.  
    > Note! This option will disable Hyper-V, if you are already using it. You should consider which Hypervisor you want to run on your PC. Having multiple installed and running at the same time might cause issues.  

2. You must allow Virtualization. This is done in the BIOS/UEFI settings. Reboot your computer, go into BIOS settings and search for something called *"Enable Virtualization Technology"* or *SVM Mode*.  
    > Note! Not all CPUs have the capability to virtulize. If in doubt, read more about your CPU on the manufacturers website. Another note, all BIOS menus are different so it is impossible to write exactly were to find the enable virtualization setting.  

### Auto resize guest display greyed out (Ubuntu as VM) 
This is due to some drivers need to be installed to the VM so it can work more interactable with VirtualBox.  

1. Start you VM (Ubuntu).  
2. Devices-> *Insert Guest Additions CD Images...*  
    - If you get an Error message (try to force eject any images that already been mounted to the VM).  
3. Open the mounted virtual disk (often named something like **VBox_...**).  
    - Open a terminal in the mounted location and execute the run script. e.g. `./autorun.sh` after it is completed, **restart** the VM.  

> Note! If you recieve this error: "This system is currently not set up to build kernel modules. Please install the gcc make perl packages from your distribution."  

Do as the instruction says (kinnda) and execute: `sudo apt-get install build-essential gcc make perl dkms` and **restart** the VM. Now, try again.  

### Don't have permission to access the Shared Folder  
1. If the share can be mounted, check the group:  
    `$ grep vboxsf /etc/group`  
2. Check groups for user:  
    `$ id <your username>`  
3. Add user to group:  
    `$ sudo usermod -a -G vboxsf <username>`  
4. Check that user was added:  
    `$ id <username>`  
5. **reboot**  

### Error when trying to save changes in Shared Folder (VM)  
Several Graphical Editors on Ubuntu have problem to save changes to Folders and Files in a Shared Folder when using VirtualBox. You might get an error like *Text file busy*.  

This has been reported and discussed many times, see: [https://unix.stackexchange.com/questions/52951/gedit-wont-save-a-file-on-a-virtualbox-share-text-file-busy](https://unix.stackexchange.com/questions/52951/gedit-wont-save-a-file-on-a-virtualbox-share-text-file-busy)  

My work around is that I teat the share as a FTP, I never work in it directly. Only use the share for staging files. When copying files to the share, I only use terminal based programs, they don't encounter this problem. Even terminal based editors don't have this problem. Commands like *cp*, *nano* etc. all work fine.  

## General Ubuntu tips  

### Activate create Document option on right click  
To activate the option to create a document on right click:  
    `$ touch ~/Templates/Empty\ Document `  

