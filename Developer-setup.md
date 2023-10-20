# git

https://git-scm.com/download

And please follow the first time set-up: https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup

A graphical UI for Git is also recommended, e.g. SourceTree: https://www.sourcetreeapp.com/

# Node version Manager

* Windows: https://github.com/coreybutler/nvm-windows/releases

# node (16.15.0)

https://nodejs.org/en/

# npm (tested with 6.13.4)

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

* `npm install npm@6.13.4 -g`

# Recommended developer Visual Studio Code Plugins
* 'Open In Default Browser'
* 'Git History', 'GitLens'
* 'Version Lens'
* 'HTML Preview', 'Markdown Preview Enhanced'
* 'ESLint', 'stylelint', 'markdownlint', 'Beautify css/sass/cscc/less'
* 'Debugger for Chrome'
* ZenHub extension for Chrome

Happy coding!


