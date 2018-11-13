# Framework

**This page contains documentation for the Beymax framework.** If you're making a bot using the pre-made suites and looking for documentation of the various commands, you're in the wrong place. Checkout one of the sub-bots listed on the right

Beymax started as a bot for our own discord server, but its features expanded we needed an easier way to manage it. Beymax's API was written with extensibility in mind, which is why it's useful as a framework for your own bots. You add the features you want, and let us handle the foundation.

The central class in the framework is `bots.core.CoreBot` which can be imported as `beymax.CoreBot`. For most use cases, you will not need to derive your own class from the CoreBot. All the features you need can be tacked onto an instance of the bot during startup.

For example, let's say you wanted a bot which responds with 'Hi there!' any time anybody says '!hi' in a channel (in general, we recommend you choose a prefix, like '!', for all your commands to distinguish them from regular messages in a channel).

```python
myBot = CoreBot()

@myBot.add_command('!hi')
async def say_hi(self, message, content):
    await self.send_message(message.channel, 'Hi there!')

myBot.run('discord bot token here')
```

That's it! Now the bot will automatically respond to any message which begins with '!hi' by saying 'Hi there!'.

---

## Decorators

There are three main decorators you can use when building your bot:

**NOTE:** Any function decorated using these decorators should be an **async** function (ie: `async def`)

* CoreBot.add_command(_command_, _\*spec_, _aliases_=None, _delimiter_=None, _empty_=False, _\*\*kwargs_):

  Use this decorator to run the decorated function whenever the given _command_ is issued. You may also provide a list of _aliases_ which will also trigger the command. There are two command
APIs, both with their own advantages.
  * If any values for _spec_ are provided, or _empty_ is set to a `True` value, the command will use the Argparse API. In this API, each value of _spec_ should be a NamedTuple returned by `bots.args.Arg()`, which follows the `argparse.ArgumentParser.add_argument()` signature. The exception being that `Arg()` takes a keyword _remainder_, which if set to `True`, sets _nargs_ to `argparse.REMAINDER`. This is simply a convenience. Additionally, if _type_ is set to 'extra', an additional argument will be added called `extra` which is an `argparse.REMAINDER` type argument. When the command is invoked, the users's message is passed through an `ArgumentParser` before being passed to the command. If the parsing succeeds, then the command will be invoked with three arguments: The bot itself, the `discord.message` object issued, and an `argparse.Namespace` object containing the parsed arguments. If parsing fails, the command is not invoked, and instead Beymax will print a usage message to the channel. If _empty_ is `True`, the Argparse API will fail to parse (and print a usage message) if any arguments are provided to the command. _kwargs_ are used in the constructor of the `ArgumentParser` used to parse command arguments
   * If _spec_ is not provided and _empty_ is false, the command will use the Legacy API. In this API, the function you decorate should take three arguments: The bot itself, the `discord.message` object issued, and an array of lowercased words in the message (useful for getting command parameters). 

* CoreBot.add_task(_interval_):

  Use this decorator to run the decorated function every _interval_ seconds. The decorated function takes only one argument: the bot itself. Note: the task interval is saved even if the bot closes, so tasks will not be run ahead of schedule if the bot restarts.

* CoreBot.add_special(_predicate_):

  Use this decorator to run the decorated function on any message for which _predicate_ is true. The _predicate_  should be a function that takes two arguments: the bot itself, and the `discord.message` object issued. It should then return True or False to indicate if the decorated function should run. The function you decorate should take three arguments: The bot itself, the `discord.message` object issued, and an array of lowercased words in the message (useful for getting command parameters).

### The `subscribe` decorator

There is one final decorator which, while used less often, is much more powerful. 

* CoreBot.subscribe(_event_):

  Use this decorator to run the decorated function whenever the specified _event_ is dispatched. _event_ is a string and there are many types of events. The decorated function should take the bot itself, followed by the name of the event, followed by a variable number of arguments (depending on the specific event). The builtin discord api dispatches events such as 'ready', 'reaction_add', 'message_delete' and [many more](https://discordapp.com/developers/docs/topics/gateway#commands-and-events-gateway-events). Additionally, Beymax commands, tasks, and special handlers are dispatched as events:
  - Commands are dispatched as '!command' (if a user sends a message starting with '!command', ie: `!poll` dispatches a `!poll` event). This event is special and is not recommended to be subscribed to for permissions reasons. Subscribed functions to any command event will run regardless of permissions models in place. Only the command function itself (decorated by `add_command`) will have permissions checked
  - Tasks are dispatched as `task:function_name` ( so if you define a function named `cleanup_data` and decorate it with `add_task`, the task event would be `task:cleanup_data`).
  - Special handlers are dispatched as `special:function_name` (so if you define a function named `delete_message` and decorate it with `add_special`, the special event would be `special:delete_message`)

  Additionally, for **all events**, the framework will dispatch `before` and `after` events. These allow for finer control of timing. For an event named `event`, `before:event` is dispatched immediately. `event` will be dispatched after the last `before:event` subscriber finishes, and `after:event` will be dispatched after the last `event` handler.

  Finally, when the bot shuts down gracefully, a `cleanup` event is dispatched, allowing any cleanup tasks to be taken care of. It is recommended that the discord api not be used during this event as, due to the nature of asynchronous loops, there is no guarantee that the discord gateway will remain active throughout this event.