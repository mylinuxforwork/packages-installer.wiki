First, you should define a place in your home directory to host the Packages Installer projects, e.g. $HOME/PackagesInstaller

Then copy the folder $HOME/.local/share/com.ml4w.packagesinstaller/template/com.your.project into your project folder.

Now you have a starting point to create your own configuration.

## Setup your project folder

Rename the new project folder that describes your installer, e.g. com.stephan.mypackages

Open your project folder and then the pkginst folder.

## Installer Description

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
 
## Define the Packages

Open the packages.json file in your text editor.
```
{
    "packages":[
        {
            "package":"package1"
        },
        {
            "package":"package2",
            "test":"package2"
        },
        {
            "package":"packagecustom"
        }
    ],
    "options":[
        {
            "name": "Option1",
            "packages":[
                {
                    "package":"package4",
                    "test":"package4"
                },
                {
                    "package":"package5"
                }
            ]
        }   
    ]
}
```
Define in the packages array all packages that the script should install. Replace package1 e.g. with kitty if you want to install the package kitty.

If you want to test that the command kitty is available after installing the package, add "test":"kitty" below.
```
        {
            "package":"kitty",
            "test":"kitty"
        },
```
The installer script will try to use the identified package manager to install kitty, e.g. sudo pacman -S kitty on Arch Linux.

## Custom Installation scripts

It's possible that the installation of a package differs between supported package managers.

In such a case, you can add a file named with the package in the related package manager folder, e.g. cliphist for dnf.

```
_addCoprRepository "wef/cliphist"
_installPackage "cliphist"
```
The script is using two functions included in the installation script.

_addCoprRepository "wef/cliphist" will all a copr repository.

_installPackage "cliphist" Will install the package cliphist afterwards.

## Installing Flatpaks

The Packages Installer comes with predefined functions to support several scenerios to install Flatpaks. Flatpaks are by default platform independent and are therefore good candidates for a multi-platform installation script.

If you want to add a flatpak to your package list, add e.g
```
                {
                    "package":"org.mozilla.firefox",
                    "type":"flatpak"
                },
```

This will install firefox from flathub with 
```
flatpak install flathub "org.mozilla.firefox"
```

If you want to install a remote hosted flatpak file, you need to create a custom installation file in the flatpak folder with the name of the flatpak id and add the following function (for the com.ml4w.welcome ML4W Dotfiles Welcome App)

```
_installFlatpakRemote "$pkg" "https://github.com/mylinuxforwork/dotfiles-welcome/releases/latest/download/$pkg.flatpak"
```
$pkg will be replaced with the flatpak id com.ml4w.welcome. The second parameter is the download link of the flatopk package.

## Run your configuration

You can run your configuration locally with

$HOME/.local/bin/packages-installer -s $HOME/PackagesInstaller com.stephan.mypackages

This will start the installer and will copy your configuration into the folder $HOME/.local/share/com.ml4w.packagesinstaller/pkginst/ for execution.

You can test your configuration on different linux distributions by providing your package on a web server or Git repository.

## Installation Log

A installation log file will be created for every installation package in $HOME/.local/share/com.ml4w.packagesinstaller/pkginst/installationpackage/log







