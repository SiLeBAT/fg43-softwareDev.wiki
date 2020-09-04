# git

https://git-scm.com/download

And please follow the first time set-up: https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup

# node (8.11.3)

https://nodejs.org/download/release/v8.11.3/

# npm (tested with 6.1.0)

## configuration for Linux/Mac (for using npm without sudo)

excerpt from: https://www.competa.com/blog/how-to-run-npm-without-sudo/

### Tell npm to install packages to home

* `npm config set prefix ~/npm`

### Fix your paths

* `nano ~/.bashrc` for Linux
* `nano ~/.bash_profile` for Mac
* add these lines and save:
* * export PATH="$PATH:$HOME/npm/bin"
* * export NODE_PATH="$NODE_PATH:$HOME/npm/lib/node_modules"
* `. ~/.bashrc` for Linux
* `. ~/.bash_profile` for Mac

### Take ownership

* `sudo chown -R $USER:`\`id -g -n $USER\`` ~/.npm`

### Reinstall your global packages if any

## update npm

* `npm install npm@6.1.0 -g`

# argon2 for mibi-portal-server

## Pre-Installation

For the library 'argon2' to compile it's C Code properly it is necessary to pre-install:

### 'build-essentials' on a linux machine

Eventually - if argon2 still does not compile - 'npm rebuild' or 'npm install' may help

### 'Command Line Developer Tools' on a Mac

shortcut for installing the tools:
* `./mibi-portal-server/npm install`
* follow prompt and install the tools, then install again to build argon2:
* `./mibi-portal-server/npm install`

### 'windows-build-tools' on a Windows machine

* `npm install -g --production windows-build-tools`

## Post-Installation

### Windows machine

argon2 >=0.23 comes with prebuild binaries. On a windows machine these has to be recompiled:

* `./mibi-portal-server/rm node_modules/argon2/lib/binding/argon2.node`
* `./mibi-portal-server/npm rebuild`

This procedure has to be repeated every time the node_modules directory is cleaned.

# MongoDB (4.2.3 / 4.2.9)

https://www.mongodb.com/try/download/community

## Install on MacOS

### Ensure the binaries are in a directory listed in your PATH environment variable

* copy the mongoDB binaries into a directory listed in your PATH variable such as /usr/local/bin
* or create symbolic links to each of these binaries from a directory listed in your PATH variable
* or modify your user’s PATH environment variable to include the mongoDB binary directory

### Create the data directory

creates the default /data/db directory:
* `mkdir -p /data/db`

### Set permissions for the data directory

* ensure that the user account running mongoDB has read and write permissions for the directory

## Run mongoDB

### With default data directory

* `mongod`

### With custom data directory

* `mongod --dbpath <path to data directory>`

## Robo 3T (GUI for MongoDB)

https://robomongo.org/download