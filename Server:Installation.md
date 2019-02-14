## Installation

You will need:
 - [Node.js](https://nodejs.org/) (Tested with v9 but should work with anything >v6)
 - [NPM](https://www.npmjs.com/) (Tested with v5.6.0/v6.0.1 but should work with lower)
 - [MongoDb](https://www.mongodb.com/) (You can also use a free mongodb instance at [mLab](https://mlab.com))


 ### NPM Installation

     npm i -g mediabutler-server
     mediabutler # It will fail to startup properly
     nano ${HOME}/.mediabutler/settings.json
     mediabutler


### Docker Installation

#### Native Docker

    docker run -d \
        --name=mongo \
        -p 27017:27017 \
        mongo:latest mongod --smallfiles --bind_ip_all
        
Please note, due to the way docker works the `--bind_ip_all` will not physically bind to all network interfaces, it's just so mongo listenes on all interfaces that appears to the docker internally. You may not need this flag, however in our testing. This was the simplist solution.

    docker create \
        --name=mediabutler \
        --link mongo:mongo \
        -e PLEX_URL=http://192.168.1.100:32400/ \
        -e DB_URL=mongodb://mongo:27017/mediabutler \
        -v ${HOME}/docker/mediabutler:/config:rw \
        -p 9876:9876 \
        mediabutler/server:latest
    docker start mediabutler

#### Docker Compose

    ---
    version: '2'
    networks:
      mb:
        driver: bridge
    services:
        mediabutler-api:
            container_name: "mediabutler"
            image: mediabutler/server:latest
            hostname: mediabutler
            environment:
                - "URL=https://example.com/mediabutler/"
                - "DB_URL=mongodb://mongo:27017/mediabutler"
                - "PLEX_URL=http://192.168.1.101:32400/"
            volumes:
                - ${HOME}/docker/mediabutler:/config:rw
            networks:
                - mb
            ports:
                - 9876:9876
            links:
                - mongo
            depends_on:
                - mongo
        mongo:
            image: mongo:latest
            container_name: "mongo"
            hostname: mongo
            environment:
                - MONGO_DATA_DIR=/data/db
                - MONGO_LOG_DIR=/dev/null
                - MONGO_URL=mongodb://mongo:27017/
            volumes:
                - ${HOME}/docker/mediabutler/db:/data/db:rw
            networks:
                - mb
            command: mongod --smallfiles --bind_ip_all