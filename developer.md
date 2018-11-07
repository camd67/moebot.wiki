# Developing with moebot
Steps to start working:
## Pre-requisites
1. If you don't have a golang environment setup yet, checkout [the official getting started docs](https://golang.org/doc/install)
2. Install [dep](https://github.com/golang/dep) which is the vendor management tool moebot uses
3. Install [docker](https://www.docker.com/). Moebot has been tested and runs on the community edition, but probably will work on the enterprise edition if you have that.
4. Install [docker-compose](https://docs.docker.com/compose/)
5. Create a [discord bot user](https://discordapp.com/developers/applications/). Make sure to enable this as a bot user and not just a normal bot. Currently `REQUIRES OAUTH2 CODE GRANT` can remain unchecked. Keep this page open for the next step
## Setting up moebot herself
1. Clone moebot into your GOPATH
1. Open a terminal and navigate to the folder you just cloned
1. Run the following commands in order in order to install all required go dependencies for moebot:
    * `cd moebot_bot`
    * `dep ensure`
    * `cd ../`
1. Create your db volume with `docker volume create moebot-data`
1. Duplicate both `pg_pass.example.txt` and `mb_config.example.txt` and rename them to `pg_pass.secret` and `mb_config.secret` respectively.
1. Replace the contents of `pg_pass.secret` with a password for moebot's database. This can be whatever you want.
    * **IMPORTANT NOTE!** For some reason the default postgres docker image doesn't strip newlines so you must make sure that this file **does not end in a newline!** You may need to open in a "dumb" text editor
1. Replace the contents of `mb_config.secret` with the information required. See [mb_config](https://github.com/camd67/moebot/wiki/mb_config) for more information on what needs to be in this file.
1. Make sure docker is running and run the following command:
    * `docker-compose up --build` - if you want to have moebot tied to your terminal session, and follow all logs (recommended for development)
    * `docker-compose up -d --build` - if you want to have moebot always running in the background. You'll have to do a `docker logs moebot -f` in order to follow the logs for moebot.
1. Moebot should be running now! Invite her to your server (`https://discordapp.com/developers/applications/<BOT ID>/oauth` has a useful URL generator) and make sure she's connected with `<PREFIX> ping`

## Speeding up development of moebot
These are some general tips to make moebot development easier.
* If your editor supports it, turn on `go fmt on file save` to stay in line style wise with the rest of the project. Every file needs to go through `go fmt`
* We have two style linters [code report](https://www.codefactor.io/repository/github/camd67/moebot) and [go report card](https://goreportcard.com/report/github.com/camd67/moebot) make sure to check them to see stuff we can improve upon and make sure your code doesn't have any errors with the tools! If there's a disagreement with the tools bring it up in the pull request and we can discuss.

## Setup (website)
* Follow setup for discord bot
* Edit your hosts file to include `127.0.0.1 local.moebot.moe`
* Go into your browser and go to `local.moebot.moe`