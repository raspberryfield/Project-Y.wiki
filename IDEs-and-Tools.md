# IDEs and Tools

## Index
- [Visual Studio Code](#visual-studio-code)  
- [Apt](#Apt)  
- [Markdown](#markdown)
    - [MarkText](#marktext)  
    - [ReText](#retext)  
    - [Visual Studio Code](#visual-studio-code)
- [Git](#git)
- [YAML](#yaml)  
- [Nautilus](#nautilus)  

# Visual Studio Code  
General IDE for several programming languages.  
Download: [https://code.visualstudio.com/docs/setup/linux](#https://code.visualstudio.com/docs/setup/linux)  

# Apt  
Apt or *Advanced Packaging Tool* is a package manager software that are often preinstalled on linux distributions such as ubuntu or debian. Apt makes it easier to install upgrade and uninstall software on your linux distro.  

Update apt (always use this command before install or upgrade so you have the latest package list):  
    `$ sudo apt-get update`  
Install new versions of your packages:  
    `$ sudo apt-get upgrade`  
These commands are often chained together:  
    `$ sudo apt-get update && apt-get upgrade`  

Working with single package:  
    `apt-get install --only-upgrade <packagename>` - This will upgrade only that single package, and only if it is installed.  
To install the package if it doesn't exist, or upgrade it if it does, you may leave out `--only-upgrade`.  


## Markdown

Documentation on GitHub are written in markdown (.md file extension indicates markdown files). I'm using the following editors:

### MarkText

MarkText is a good editor for more comprehensive documentation in markdown. You can download it here: [marktext.app](https://marktext.app/)  

For Linux, MarkText comes as an .AppImage file (an executable file that doesn't need installation).

Make sure that the downloaded file has the right permission to be executable  
    `$ chmod +x marktext-%version%-x86_64.AppImage`

You can run it from terminal with this command:  
    `$ ./marktext-%version%-x86_64.AppImage`

> Tip! Save all .appimage files in one directory, e.g. Apps.

If you want the .appimage file to be integrated with your desktop, you need to manually create a desktop file in:
```~/.local/share/applications/<your_desktop_file.desktop>``` :

    [Desktop Entry]
    Name=MarkText
    Comment=Markdown editor.
    Exec=/home/<your user>/Apps/MarkText/marktext.appimage
    Icon=/home/<your user>/Apps/MarkText/mark-text-logo-small.png
    Terminal=false
    Type=Application
    Categories=Development

*~/.local/share/applications/marktext.desktop*

### ReText
ReText is the editor I use the most. Please support it here: [https://github.com/retext-project](https://github.com/retext-project)

Install ReText with the following command:  
`$ apt install retext`

### Visual Studio Code
You can also edit markdown files in visual studio code, read more about it here:  
[https://code.visualstudio.com/docs/languages/markdown](https://code.visualstudio.com/docs/languages/markdown)  

Previw markdown:  
    `Ctrl+Shift+v`  

Back to [Index](#index)  

## Git  
Git is the version handling program of this project. Git is by far the most popular version handling program. As a developer, git should be in your toolbox.  

When working with git and GitHub, I recommend to use SSH key for authentication to GitHub. Read more here: [https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh).  

SSH is an authentication method that UNIX based systems often uses.  

Back to [Index](#index)  

## YAML
YAML is a data-serialization language. It is often used for configuration files. Docker compose uses  YAML files. The file extension for YAML is .yaml or .yml (.yml is the most commonly used).  

To validate a YAML file, one can use **yamllint**.

Install yamllint:  
    `$ sudo apt-get install yamllint`

Help:  
    `$ yamllint -h`

Usage:  
    `$ yamllint <my-file.yml>`  

Back to [Index](#index) 

## Nautilus  
Nautilus is the official file manager for the GNOME desktop. It is used for sftp file transfers in some tutorials in project-Y. The default file manager on Ubuntu is often nautilus and an installation is not required.    

You can read more about it here: [https://installati.one/ubuntu/20.04/nautilus/](https://installati.one/ubuntu/20.04/nautilus/).  

Install nautilus:  
    `$ sudo apt-get update`  
    `$ sudo apt-get -y install nautilus`  

Back to [Index](#index)