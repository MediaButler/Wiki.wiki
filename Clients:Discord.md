# Discord Bot

We currently recommend using the MediaButler-BETA bot and is our publicly hosted Discord bot, there is no real "setting it up" involved other than inviting it to your Discord Server, logging in and telling it where to find your Server. 

## Inviting the bot

You can invite the MediaButler-BETA Discord bot to your server by [clicking here](https://discordapp.com/api/oauth2/authorize?client_id=354733331717554179&permissions=1446509648&scope=bot)

## Utilising Bot

### Prefix

For this page, we will assume you have a prefix of `!` as it is the default prefix. However you can change your prefix by using the `!bot prefix` command. Eg:

    !bot prefix &

### Login

Logging in, is something that every Discord user will have to do, as it allows the bot to obtain the necessary tokens to communicate with the MediaButler Server. Just run `!login` and follow the on screen instructions.

This command takes no parameters.

### Selecting Plex Server

Selecting Plex Server is something only a Discord Server Admin and Plex Server Admin can perform. It will link your Discord Server to your MediaButler Server so everyone can perform the available commands to the right MediaButler Server. This only needs to be performed once (unless you kick the bot from the discord server in which that erases the configuration). You can do this by running `!server` and following the instructions.