A more Pythonic way of defining your plugin's commands is to use decorators. For example, instead of writing your plugin like this:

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

You can use decorators to write it like this:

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

The `@command` decorator can accept either a list of triggers, or a single trigger as a string.

The `@help` decorator accepts a single help line. Simply add multiple decorators to create multiple help lines.