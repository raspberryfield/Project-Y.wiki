# IDEs and Tools

## Index
- [Markdown](#markdown)
    - [MarkText](#marktext)  
    - [ReText](#retext)  
    - [Visual Studio Code](#visual-studio-code)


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
```*~/.local/share/applications/*``` .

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

Back to [Index](#index)  

## Git  
Git is the version handling program of this project. Git is by far the most popular version handling program. As a developer, git should be in your toolbox of known programs.  

Back to [Index](#index) 
