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

Note: The default command prefix is a period (`.`). Currently the only way to change this is by modifying the `command_regex` variable in `CardinalBot.py`. Things could be a little wonky.

Plugins objects should be comprised of two different types of methods (though neither are required to exist within a plugin.) Private methods, which should be prefixed with an underscore and can only be used internally, and public methods which are typically how you will define commands.

Commands are just the methods that Cardinal will route messages to when it detects that a command has been called. They should accept four arguments. The first argument passed in will be the instance of `CardinalBot`. The second is the return from a `re.match()` call, containing three groups (nick, ident, and vhost). The third argument will be the channel to respond to. This is typically the channel the message was received in. However, if the message occurred in a PM, it will hold the sender's nick. Finally, the fourth argument will be the full message received.

An example of a function definition for a command is as follows:

```python
def hello(self, cardinal, user, channel, msg):
```

### Command attributes

Command methods should also contain a couple of attributes. The first is a `commands` attribute, which should be a list of commands that Cardinal should respond to. For example, if Cardinal should respond to ".hello" or "Cardinal: hello", the list should contain the term `hello`. The second is the `help` attribute. This may be either a string, or a list of strings, to be sent when the included `help` command is called, with the command function as its parameter. If the attribute is a list of strings, each string will be sent separately. It is recommended that you use a list of two strings, with one briefly describing the command, and the second providing syntax.

```python
hello.commands = ['hello', 'hi']
hello.help = ["Responds to the user with a greeting.",
              "Syntax: .hello [user to greet]"]
```

Setting these properties in your class definition can be a little ugly however, so a [more Pythonic option using decorators](https://github.com/JohnMaguire/Cardinal/wiki/Command-Decorators) is also provided.

Note: When writing syntax for your command, square bracket notation should be used for optional parameters, while angled brackets (`<>`) should be used for required parameters.

Lastly, they may contain a `regex` attribute, either as an alternative to a `command` attribute, or in addition to the `command` attribute. If the regex is detected in any received message, the command will be called.

```python
hello.regex = r'^hello$'
```

### Putting it all together
```python
class HelloWorldPlugin(object):
    def hello(self, cardinal, user, channel, msg):
        nick, ident, vhost = user.group(1), user.group(2), user.group(3)
        cardinal.sendMsg(channel, "Hello %s!" % nick)
    hello.commands = ['hello', 'hi']
    hello.help = ["Responds to the user with a greeting.",
                  "Syntax: .hello [user to greet]"]

def setup():
    return HelloWorldPlugin()
```


#### Built-in functionality
`cardinal.sendMsg()` is one of a few [built-in Cardinal methods](https://github.com/JohnMaguire/Cardinal/wiki/Cardinal-Methods).

### Event-based Plugins
Cardinal also supports events as of version 2.0. Built-in are the core IRC events:

* `irc.invite` - 2 arguments (inviter, channel)
* `irc.privmsg` - 3 arguments (sender, channel, message)
* `irc.notice` - 3 arguments (sender, channel, message)
* `irc.nick` - 2 arguments (changer, new nick)
* `irc.mode` - 3 arguments(setter, channel, mode)
* `irc.join` - 2 arguments (joiner, channel)
* `irc.part` - 3 arguments (leaver, channel, message)
* `irc.kick` - 4 arguments (kicker, channel, kicked nick, message)
* `irc.quit` - 2 arguments (quitter, message)

You can read about how to register events and event callbacks [here](https://github.com/JohnMaguire/Cardinal/wiki/Events).