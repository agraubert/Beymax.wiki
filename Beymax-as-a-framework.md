# Framework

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

* CoreBot.add_command(_*commands_):

  Use this decorator to run the decorated function whenever any of the given _commands_ are issued. The function you decorate should take three arguments: The bot itself, the `discord.message` object issued, and an array of lowercased words in the message (useful for getting command parameters).

* CoreBot.add_task(_interval_):

  Use this decorator to run the decorated function every _interval_ seconds. The decorated function takes only one argument: the bot itself. Note: the task interval is saved even if the bot closes, so tasks will not be run ahead of schedule if the bot restarts.

* CoreBot.add_special(_predicate_):

  Use this decorator to run the decorated function on any message for which _predicate_ is true. The _predicate_  should be a function that takes two arguments: the bot itself, and the `discord.message` object issued. It should then return True or False to indicate if the decorated function should run. The function you decorate should take three arguments: The bot itself, the `discord.message` object issued, and an array of lowercased words in the message (useful for getting command parameters).


---

More to come