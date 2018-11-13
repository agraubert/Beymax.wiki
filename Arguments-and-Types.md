# Argparse api

By default, registered command handler coroutines take three arguments:
* The bot object
* The message object
* A whitespace delimited, lowercased list of strings in the message

However, but providing `Arg` objects to the `@bot.add_command` decorator, the last argument becomes an `argparse.Namespace` object with attributes defined by the expected arguments. 

* Arg(_\*args_, _remainder_=`False`, _\*\*kwargs_)

    Takes arguments and keyword arguments exactly like the argparse.ArgumentParser.add_argument
    method with two exceptions:

    * Setting remainder to True, sets the value of the 'nargs' keyword argument to be
    argparse.REMAINDER. This is simply a convenience to avoid having to import argparse
    * If the 'type' keyword argument is set to 'extra', this argument will be defined
    exactly as expected (given the arguments) except that 'type' is set to the default str.
    Additionally, another argument will be added with the name 'extra', 'nargs' set to
    argparse.REMAINDER, and the 'metavar' will be set to the empty string. This attains
    a similar result to setting 'nargs' to '+', but allows special handling of the first
    word

    Note: The first argument is the name of this argument, and will specify the attribute
    on the Namespace where the argument value can be obtained


For example, registering a command as follows:
```python
@bot.add_command(
    '_payout',
    Arg('user', type=UserType(bot), help="Username or ID"),
    Arg('amount', type=int, help="Amount to pay"),
    Arg('type', choices=['xp', 'tokens'], help="Type of payout (xp or tokens)")
)
async def cmd_payout(self, message, args):
    pass
```

The command will expect the following syntax: `!_payout <user> <amount> <xp/tokens>`.  The first argument (after the command word) must be a reference to a user, because _type_ was set to a `UserType` (see types below). The second argument must be a string which can be parsed to an `int`, and the last must either be `'xp'` or `'tokens'`. 

The Namespace object _args_ which gets passed to the coroutine `cmd_payout` will have the following three attributes, for these arguments:
* _user_ : The `User` object which was parsed by whatever string reference was given in the command
* _amount_ : The integer amount of resources to be granted
* _type_ : A string, either `'xp'` or `'tokens'` to specify what resource type to grant.

So, for example, if a user sent the message `!_payout some_username 10 tokens` the user whose name is 'some_username' would receive 10 tokens.

## Errors

If commands are missing arguments, contain too many arguments, or strings in the command cannot be cast to the required types, the command will not run. Instead, the client will post a message in the same channel where the command was invoked which contains the command handler's docstring (which is expected to be it's help text) and an error message indicating why the invocation failed to match the command syntax.


### Types

The `args` module also includes several predefined `Type` objects suitable for discord, which can be passed to the _type_ parameter of `Args()` in order to parse strings into discord objects.

* ServerType(_client_, _by\_name_=`True`, _by\_id_=`True`, _nullable_=`False`)

    Constructs a `ServerType` object, which is used by the `argparse` backend to parse a string into a `discord.Server` object. _by\_name_ and _by\_id_ specify whether the server can be matched by name or id (respectively). If _nullable_ is True, an unmatched reference will return `False` instead of failing the command.

* RoleType(_client_, _by\_name_=`True`, _by\_id_=`True`, _nullable_=`False`)

    Constructs a `RoleType` object which is used by the `argparse` backend to parse a string into a `discord.Role` object. Arguments behave identically to `ServerType`. Roles are searched within the primary server first, then all others

* ChannelType(_client_, _by\_name_=`True`, _by\_id_=`True`, _nullable_=`False`)

    Constructs a `ChannelType` object which is used by the `argparse` backend to parse a string into a `discord.Channel` object. Arguments behave identically to `ServerType`. Channels are searched within the primary server first, then all others

* UserType(_client_, _by\_name_=`True`, _by\_id_=`True`, _by\_nick_=`True`, _nullable_=`False`, _mentions_=`True`)

    Constructs a `UserType` object which is used by the `argparse` backend to parse a string into a `discord.Member` object. If _by\_nick_ is `True` (default), the reference may also be a user's nickname in the server in addition to the user's username and id (if those fields are enabled). If _mentions_ is `True` (default), the reference may also be a discord Mention. Other arguments behave identically to `ServerType`. Users are searched within the primary server first, then all others

* DateType

    A predefined type (pass `DateType` directly to _type_ instead of calling a constructor). Matches strings in MM/DD/YYYY date format and returns a `datetime.datetime` object.  If the argument does not match that timestamp format, the command fails

* DollarType

    A predefined type (pass `DollarType` directly to _type_ instead of calling a constructor). Matches strings which start with a dollar sign ('$') and returns the float value of the amount. If the argument does not start with '$' or cannot be interpreted as a float, the command fails