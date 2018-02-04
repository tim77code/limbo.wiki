# Under construction by David Chaiken

## Welcome!

This document describes how to install the software needed to perform the labs in this class on a Windows personal computer.  We have purposefully kept the number of tools to a minimum: you'll need Git to load the source code onto your PC, and Docker to build, test, run, and ultimately deploy Limbo.

## Installing Docker

* Before starting this installation, save all of your work because the process will log you out at least once and may require you to restart Windows.
* In your browser, open the [Download Docker for Windows](https://docs.docker.com/docker-for-windows/install/#download-docker-for-windows) web page and click on the "Get Docker for (Windows Stable)" box, which will download Docker for Windows Installer.exe.  If Windows asks what you want to do with this download, select Run.  You can also select "Save" and then run the installer after the download is complete.
* Hit the Yes button on the dialog box that says, "Do you want to allow this app to make changes to your device?"
* The installation process should result in a dialog box that provides the Docker for Windows version number and a message that says, "Installation succeeded."  Click the button that says "Close and log out."
* After logging back into Windows, you should see a message that says, " Docker is starting... This will only take a few seconds."
* You may then see a message that says, "Hyper-V and Containers features are not enabled.  Do you want to eanble them for Docker to be able to work properly?  Your computer will restart automatically."  Hit the Ok button.  If Windows does not restart automatically, restart manually.
* You may then see a message that says, "Containers feature is not enabled.  Do you want to enable it for Docker to be able to work properly?  Your computer will restart automatically."  Hit the Ok button and wait for Windows to restart.  If Windows does not restart automatically, restart manually.

## Starting Docker

* Windows should start Docker automatically after the last restart in the installation process documented above.
* You may see a message that says, "Not enough memory to start Docker.  You are trying to start Docker but you don't have enough memory.  Free some memory of change your settings."  If you see this message:
  * Hit the OK button.
  * In the system tray on the bottom of the screen, find the Docker whale.  Do to the memory configuration problem, it will be red in color.
  * Right click on the Docker whale and select the "Settings..." option.
  * Click on the Advanced tab and move the memory slider from 2048MB to 1024MB.
  * Hit the Apply button.
  * You should see a message that says, "Docker is restarting.  This may take some time."
* Watch the Docker whale icon in the system tray.  It should eventually stop moving.  When you hover over the icon, it should say, "Docker is running."
* To confirm that Docker is running, open a Windows PowerShell.
* Running ```docker ps``` and ```docker images``` should result in output that looks like this:
```
> docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
> docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
```

## Installing git

* In your browser, open the [Downloading git](https://git-scm.com/download/win) web page.
* The git installer will start downloading automatically.  Select "Run" when Windows asks what you want to do with the installer executable.
* Hit the Yes button on the dialog box that says, "Do you want to allow this app to make changes to your device?"
* Follow the following steps in the installer window:
  * Hit "Next" on the dialog box that shows the GNU General Public License.
  * Hit "Next" to accept the default Destination Location.
  * Hit "Next" to accept the default Components.
  * Hit "Next" to accept the default Start Menu Folder.
  * Select your preferred default editor, and then hit "Next."
  * Hit "Next" to Use Git from the Windows Command Prompt.
  * Hit "Next" to Use the OpenSSL library.
  * Hit "Next" to Checkout Windows-style, commit Unix-style line endings.
  * Select "Use Windows' default console window" and then hit "Next."
  * Do not modify the extra options, and hit "Install."
  * Wait for the installation to complete.
  * Unselect "View Release Notes."
  * Hit "Finish."
If you see a banner that starts with something like this, then you're ready to go: ```git version 2.15.0```

Otherwise, you will likely see this response: ```xcode-select: note: no developer tools were found at '/Applications/Xcode.app', requesting install. Choose an option in the dialog to download the command line developer tools.```

You should also see a dialog box that says, 'The "Git" command requires the command line developer tools.  Would you like to install the tools now?'  Click the "Install" button.  Then click on the license agreement "Agree" button.  Then, wait for the software installation process to complete.

Try running ```git --version``` again.  If not, ask for help from an instructor or another student.
