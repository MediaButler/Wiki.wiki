# macOS Installation

To install on macOS you will likely need to install the [Homebrew](https://brew.sh/) package to install some dependancies (macOS uses outdated versions of some applications).

## Installing Homebrew and dependancies

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    brew tap mongodb/brew
    brew install bash gnu-sed node jq mongodb-community@4.0
    brew services start mongodb-community@4.0

## Installing MediaButler 

    npm i -g mediabutler-server pm2
    PLEX_URL=http://127.0.0.1:32400/ DB_URL=mongodb://127.0.0.1:27017/mediabutler pm2 start mediabutler

You should now be able to access http://127.0.0.1:9876/ and be greeted with a "Hello World!" message. This completes the installation of MediaButler Server

# Starting and stopping MediaButler

After the initial installation of MediaButler above, you will notice that we had to supply a `PLEX_URL` and `DB_URL` as part of the initial startup process. You should not need to set this again afterwards. You should be able to control starting and stopping of the MediaButler server with the pm2 package.

    pm2 stop mediabutler
    pm2 restart mediabutler
    pm2 start mediabutler

We would also recommend reading the documentation of pm2 for further support with starting and stopping

# Updating

Updating MediaButler is quite simple, you just run the npm installation again and tell the server to restart.

    npm i -g mediabutler-server@latest
    pm2 restart mediabutler
