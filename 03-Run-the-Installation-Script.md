You can run your configuration locally with

$HOME/.local/bin/packages-installer -s $HOME/PackagesInstaller com.stephan.mypackages

This will start the installer and will copy your configuration into the folder $HOME/.local/share/com.ml4w.packagesinstaller/pkginst/ for execution.

You can test your configuration on different linux distributions by providing your package on a web server or Git repository.

## Parameters

Please enter $HOME/.local/bin/packages-installer -h to see all parameters:

```
Usage: /home/raabe/.local/bin/packages-installer [-h|--help] [-y|--assumeyes] [-i|--installed] [-a|--aurhelper AURHELPER] [-p|--packagemanager PACKAGEMANAGER] [-h|--help] pkginstpackage

pkginst package must be available in /home/raabe/.local/share/com.ml4w.packagesinstaller/pkginst/

Options:
  -s, --source SOURCE                 Path to a local project folder or an url to a remote .pkginst file
  -p, --packagemanager PACKAGEMANAGER Choose between apt, dnf, pacman, zypper
  -a, --aurhelper AURHELPER           Define the Aur Helper in case of pacman for Arch based distributions
  -i, --installed                     Shows all main packages that will be installed
  -i, --installed                     Shows all main packages that will be installed
  -y, --assumeyes                     Assume yes for all confirmation dialogs
  -h, --help                          Display this help message

:: Packages Installer 0.5
:: https://github.com/mylinuxforwork/packages-installer
```

## Installation Log

A installation log file will be created for every installation package in $HOME/.local/share/com.ml4w.packagesinstaller/pkginst/installationpackage/log






