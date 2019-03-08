# Windows Installation

To Download and run the latest Node.js Installer for Windows, head on over to the [Node.Js Download Center](https://nodejs.org/en/download/)

Follow the Guide for Installing MongoDB [Here](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/)

Open an Administrative Command Prompt and enter the following

    npm i -g mediabutler-server pm2
    setx PLEX_URL http://192.168.1.101:32400/
    setx DB_URL mongodb://127.0.0.1:27017/mediabutler
    pm2 start mediabutler
