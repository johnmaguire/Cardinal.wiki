To avoid making you deal with Twisted's `IRCClient` implementation details, the `CardinalBot` class contains a few methods that are useful for plugin developers. These are accessible via the first argument passed to your commands (i.e. `cardinal`).

## Sending messages
`CardinalBot.sendMsg()` lets you send a message to a channel or user.

```
Wrapper command to send messages.

Keyword arguments:
  channel -- Channel to send message to.
  message -- Message to send.
  length -- Length of message. Twisted will calculate if None given.
```

## Fetching configuration
`CardinalBot.config()` allows you to access the current state of configuration of any loaded plugin. This MUST NOT be called in the constructor of plugins, as `CardinalBot.config()` will not yet be loaded. It can however be called within other methods of your plugins (such as when responding to a command), to view the config values of other loaded plugins. You can find an example in the standard `help` plugin, where we look for bot owners specified in the `admin` plugin's config.

```
Returns a given loaded plugin's config.

Keyword arguments:
  plugin -- String containing a plugin name.

Returns:
  dict -- Dictionary containing plugin config.

Raises:
  ConfigNotFoundError - When config can't be found for the plugin.
```


## Disconnecting from the server
`CardinalBot.disconnect()` safely disconnects from the network.

```
Wrapper command to quit Cardinal.

Keyword arguments:
  message -- Message to insert into QUIT, if any.
```
