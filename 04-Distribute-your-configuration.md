If your tests went successful, you should try your installation script on the linux distributions that you want to support. The best would be to test in Virtual Machines like Qemu/KVM, virtualbox, etc.

## Pack your installation

Open your project folder, e.g. PackagesInstaller and compress your project as a ZIP file. Give the ZIP file the extensiion .pkginst.
```
com.stephan.myinstallationpackage.pkginst
```
Transfer this file to your webserver or Git remote repository.

Now you can share the following command with others, e.g. if you host the pkginst file on GitHub:

```
curl -s https://raw.githubusercontent.com/mylinuxforwork/packages-installer/main/setup.sh | bash -s -- -s https://raw.githubusercontent.com/YOURUSER/YOURREPOSITORY/main/com.stephan.myinstallationpackage.pkginst com.stephan.myinstallationpackage
```
This will download the latest version of the Packages Installer script to the user and the download, extract and start your custom confirmation.

