Cardinal supports events as of version 2.0. Built-in are the following core IRC events:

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

## Consuming Events
Except for "new nick" for the `irc.nick` event and "kicked nick" for the `irc.kick` event, the user arguments are the same as for commands: Three groups returned by `re.match` that contain a user's nick, user identity, and hostname. Also, similarly to commands, event handlers (callbacks triggered when an event fires) all must take an extra first parameter that is the instance of `CardinalBot`. An event handler for `irc.invite` looks like this:

```python
class InviteJoinPlugin(object):
    def join_channel(self, cardinal, user, channel):
        """Callback for irc.invite that joins a channel"""
        cardinal.join(channel)
```

This would cause Cardinal to join the channel that she was invited to. You should register handlers for events in the `__init__` method of your plugin, and remove handlers you registered in the `close` method of your plugin (called when your plugin is closed by Cardinal.) When registering handlers, you will receive a "callback ID" back from Cardinal. You must hold onto this in order to remove the callback later. For example:

```python
class InviteJoinPlugin(object):
    def __init__(self, cardinal):
        """Register our callback and save the callback ID"""
        self.callback_id = cardinal.event_manager.register_callback("irc.invite", self.join_channel)

    def close(self, cardinal):
        """When the plugin is closed, removes our callback"""
        cardinal.event_manager.remove_callback("irc.invite", self.callback_id)
```

### Using the Event Decorator
_New in version 2.1_: To simplify the process of registering callbacks, you can alternatively use the `@event` decorator to have Cardinal's plugin manager register the callback for you when the plugin is loaded, and remove it when your plugin is unloaded (or reloaded). Here's code from the actual `join_on_invite` plugin:

```python
from cardinal.decorators import event

class InviteJoinPlugin(object):
    @event('irc.invite')
    def join_channel(self, cardinal, user, channel):
        cardinal.join(channel)

def setup(cardinal):
    return InviteJoinPlugin()
```

## Creating events
Registering events is easy too. Simply call `EventManager.register()` (accessible from within an event handler or command method as `cardinal.event_manager.register()` with the name of your event, and the number of parameters that will be passed in when you fire the event. Preferably, your event should be prefixed with the name of your plugin, followed by a period. For example `urls.match` for a `urls` plugin that found a matching URL. For example:

```python
class URLsPlugin(object):
    def __init__(self, cardinal):
        """Register our event"""
        cardinal.event_manager.register('urls.match', 1)

    def close(self, cardinal):
        "Remove the event"""
        cardinal.event_manager.remove('urls.match')
```

It is important to remove the event in the `close` method of your plugin. If you don't, and your plugin is reloaded, you will not be able to re-register the event. Once you have your event registered in your plugin. You can call `cardinal.event_manager.fire`, with the first parameter as the name of your event, and the rest of the parameters the ones you want to pass to the event handlers. You may check the boolean return value of `cardinal.plugins.EventManager.fire()` in order to find out whether an event handler did something with your event.

### Refusing events
If your event handler is triggered by an event, but for some reason you would like to "refuse" the event (say you are looking for a specific type of URL, and the URL that was provided did not match), you can throw a `cardinal.exceptions.EventRejectedMessage` exception, and the return value of `cardinal.plugins.EventManager.fire()` will not be set to `True`.