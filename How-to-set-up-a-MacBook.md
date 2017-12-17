This document describes how to set up a MacBook so that it can be used for limbo development and deployment.  It essentially provides the prerequisites for document titled [https://github.com/tim77code/limbo/wiki/How-to-build,-test,-and-deploy](How to build, test, and deploy).

## Installing Docker

* In your browser, open the [https://docs.docker.com/docker-for-mac/install/#download-docker-for-mac](Download Docker for Mac) web page and click on the "Get Docker for Mac (Stable)" box, which will download Docker.dmg.
* 

## Installing command-line developer tools (e.g. make)

* In a terminal window, run this command: ```make```

* $ brew cask install docker
* $ brew install docker
* $ brew install docker-compose

Click on /Applications/Docker and watch whale light up in the menu bar.

* $ git clone git@github.com:<git username>/limbo.git limbo-personal
* $ git remote add upstream https://github.com/tim77code/limbo.git
