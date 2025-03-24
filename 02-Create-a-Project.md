First, you should define a place in your home directory to host the Packages Installer projects, e.g. $HOME/PackagesInstaller

Then copy the folder $HOME/.local/share/com.ml4w.packagesinstaller/template/com.your.project into your project folder.

Now you have a starting point to create your own configuration.

## Setup your project folder

Rename the new project folder that describes your installer, e.g. com.stephan.mypackages

Open your project folder and then the pkginst folder.

## Describe your project

Open the file config.json and overwrite the existing sample values with your project specifications:
```
{
    "name": "Configuration Name",
    "description": "A short description",
    "homepage": "https://yourhomepage.com",
    "author": "Your Name",
    "copyright": "2025",
    "managers": [
        "apt",
        "dnf",
        "pacman",
        "zypper"
    ]
}
```
The managers array should include all package managers that you support with your installation script.
 

