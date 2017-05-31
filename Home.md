# Cardinal Wiki
This wiki has been created in the hopes that it will serve as the main source of information regarding plugin development for Cardinal, as well as the architecture and internals of the bot.

## Introduction
Cardinal is an [IRC bot](https://en.wikipedia.org/wiki/IRC_bot), neither a client nor a server. An IRC bot 
> connects to Internet Relay Chat as a client, and so appears to other IRC users as another user. An IRC bot differs from a regular client in that instead of providing interactive access to IRC for a human user, it performs automated functions."

## Config

Cardinal has some default set of configurations when you clone it from github,

* `nickname` (The nickname Cardinal assumes) as `Cardinal` 
* `network` (IRC server Cardinal connects to) as `irc.freenode.net`
* `port` (IRC server port) as `6667`
* `ssl` (Use secure connection to IRC server) set to `False`

To change the configuration, one must modify the configuration file accordingly after renaming the sample configuration `config.json.example` to `config.json`.

## Usage

* Start the bot by running `Cardinal.py`.

    `python Cardinal.py`
* Connect to the IRC server using an IRC client or a browser frontend. For example, one can connect to freenode.net by using http://webchat.freenode.net/.