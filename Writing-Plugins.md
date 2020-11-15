Writing plugins is designed to be simple and quick with Cardinal, while still providing a ton of power. To get started, simply create a sub-directory within `plugins/`, add an empty `__init__.py` file, and create a `plugin.py` file to contain your plugin.

The `plugin.py` file must contain two things: a plugin object, and a function called `setup()` which creates and returns an instance of your plugin object. `setup()` may accept zero, one, or two arguments. If one argument is specified, the instance of `CardinalBot` will be passed into it, allowing you to pass it to the plugin instance. If two arguments are specified, the second argument will receive your plugin's config (this should be either `config.json` or `config.yaml` within the plugin directory.)

Additionally, a `close()` function may optionally be defined on the returned object. If it is, it will be called whenever the plugin is unloaded (including reloads.)

```python
class HelloWorldPlugin(object):
    def close(self, cardinal):
        pass

def setup():
    return HelloWorldPlugin()
```

### Adding commands to a plugin

_Note: The default command prefix is a period (`.`). Currently the only way to change this is by modifying the `command_regex` variable in `CardinalBot.py`. Things could be a little wonky._

Commands are just methods on your plugin object that Cardinal will route messages to when it detects a command has been called. They should accept four arguments.

The first argument passed in will be the instance of `CardinalBot`.

The second is the return from a `re.match()` call, containing three groups (nick, ident, and vhost).

The third argument will be the channel to respond to (channel name if received in a channel, or the sender's name if received in PM).

Finally, the fourth argument will be the full message received.

An example of a function definition for a command is as follows:

```python
def hello(self, cardinal, user, channel, msg):
```

To let Cardinal know that you want to respond to a given command, simply use the `@command` decorator. Additionally, you can use the `@help` decorator to specify a response that should be given to `.help <command name>` (this feature is provided by the built-in `help` plugin).

```python
from cardinal.decorators import command, help

# ...

@command(['hello', 'hi'])
@help("Responds to the user with a greeting.")
@help("Syntax: .hello [user to greet]")
```

It's recommended that you provide two help lines: The first, a brief description of what the command does. Second, an example of the syntax.

You can use `[]` to denote optional arguments, `<>` to denote required arguments, and `[var [var [..]]]` to denote lists. These rules are not enforced though, so you're free to come up with your own notation.

### Responding to regular expressions

You can set the `.regex` attribute on your command method to set an expression that will trigger it to be called. For example, to respond to a message containing only "hello":

```python
hello.regex = r'^hello$'
```

### Putting it all together
```python
from cardinal.decorators import command, help

class HelloWorldPlugin(object):
    @command(['hello', 'hi'])
    @help("Responds to the user with a greeting.")
    @help("Syntax: .hello [user to greet]")
    def hello(self, cardinal, user, channel, msg):
        nick, ident, vhost = user.group(1), user.group(2), user.group(3)
        cardinal.sendMsg(channel, "Hello %s!" % nick)

def setup():
    return HelloWorldPlugin()
```


#### Built-in functionality
`cardinal.sendMsg()` is one of a few [built-in Cardinal methods](https://github.com/JohnMaguire/Cardinal/wiki/Cardinal-Methods).

### Event-based Plugins
Cardinal also supports events as of version 2.0. Built-in are the core IRC events:

* `irc.raw` - 2 arguments (command, message) -- _Available since v2.2.0_
* `irc.invite` - 2 arguments (inviter, channel)
* `irc.privmsg` - 3 arguments (sender, channel, message)
* `irc.notice` - 3 arguments (sender, channel, message)
* `irc.nick` - 2 arguments (changer, new nick)
* `irc.mode` - 3 arguments(setter, channel, mode)
* `irc.join` - 2 arguments (joiner, channel)
* `irc.part` - 3 arguments (leaver, channel, message)
* `irc.kick` - 4 arguments (kicker, channel, kicked nick, message)
* `irc.quit` - 2 arguments (quitter, message)

You can read about how to register events and event callbacks [here](https://github.com/JohnMaguire/Cardinal/wiki/Cardinal-Events).