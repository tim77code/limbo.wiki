## Welcome!

This document describes how to set up a MacBook so that it can be used for limbo development and deployment.  It essentially provides the MacBook-specific prerequisites for document titled [How to build, test, and deploy](https://github.com/tim77code/limbo/wiki/How-to-build,-test,-and-deploy).  See the build/test/deploy document for a description of the intended audience for this document.  See the [account set-up](https://github.com/tim77code/limbo/wiki/How-to-set-up-accounts)  document for generic prerequisites.

## Installing Docker

* In your browser, open the [Download Docker for Mac](https://docs.docker.com/docker-for-mac/install/#download-docker-for-mac) web page and click on the "Get Docker for Mac (Stable)" box, which will download Docker.dmg.
* In a terminal window, change directory to the location where Docker.dmg was downloaded, most likely: ```cd ~/Downloads```
* Verify the checksum of the file.
  * Securely download [the checksum](https://download.docker.com/mac/stable/Docker.dmg.sha256sum): ```curl -O https://download.docker.com/mac/stable/Docker.dmg.sha256sum```
  * Verify the checksum: ```shasum -a 256 -c Docker.dmg.sha256sum``` The response should be: ```Docker.dmg: OK```
* Open Docker.dmg by double-clicking on it or from the command line: ```open Docker.dmg```
* Drag and drop the Docker icon onto the Applications icon.

### Alternate instructions if you use [Homebrew](https://brew.sh/):

* $ brew cask install docker
* $ brew install docker
* $ brew install docker-compose

## Starting Docker

* Double-click on the Applications icon.
* Double-click on the Docker whale icon, and answer "Open" if you see a message that says, '"Docker" is an application downloaded from the Internet.  Are you sure you want to open it?'
* Click "Next" on the Docker Welcome dialog box.
* Hit "OK" on the dialog box that says "Docker needs privileged access."
* Enter your password on the next window and hit the blue button (which may or may not say "OK" or "Confirm" on it).
* Wait until the Docker watch whale lights up in the menu bar and you see the "Docker is now up and running!" message.  You do not need to click the "Sign in / Create a Docker ID" button.  Click the Docker watch whale in the menu bar a couple of times to clear the status window on your screen.

## Installing command-line developer tools (e.g. make)

* In a terminal window, run this command: ```make -v```

If you see a banner that starts with something like this, then you're ready to go: ```GNU Make 3.81```

Otherwise, you will likely see this response: ```xcode-select: note: no developer tools were found at '/Applications/Xcode.app', requesting install. Choose an option in the dialog to download the command line developer tools.```

You should also see a dialog box that says, 'The "make" command requires the command line developer tools.  Would you like to install the tools now?'  Click the "Install" button.  Then click on the license agreement "Agree" button.  Then, wait for the software installation process to complete.

Try running ```make -v``` again.  If it works, say something like "Thanks, [rms](https://stallman.org/)" or "[GNU](https://www.gnu.org/gnu/gnu-history.en.html)'s Not Unix" and go to the next step.  Otherwise, ask for help from an instructor or another student.

## Downloading the source code using git

* Follow the [directions for setting up your github account](https://github.com/tim77code/limbo/wiki/How-to-set-up-accounts), if you haven't done so already.
* Make a directory for the source code.  For example: ```cd ~ ; mkdir ~/src ; cd ~/src```
* Get a local copy of your limbo repo: ```git clone git@github.com:<git username>/limbo.git limbo-personal```
* Switch into the repo directory: ```cd limbo-personal```
* Add the class repo as the "upstream" of your local copy: ```git remote add upstream https://github.com/tim77code/limbo.git```

