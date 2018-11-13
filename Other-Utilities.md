# Synchronized Databases

**This page contains documentation for the Beymax framework.** If you're making a bot using the pre-made suites and looking for documentation of the various commands, you're in the wrong place. Checkout one of the sub-bots listed on the right

Often commands and tasks need to save and read data which persists even if the bot is restarted. However, since coroutines may be paused and run out of order as they await other tasks, synchronized access to these resources is required.

* Database(_filename_, _default_=`None`)

    Constructs a new `Database` object, suitable for accessing a .json file with dictionary-like structure. _filename_ is the .json file to open and _default_ is the fallback value if the file is not found. If _default_ is `None`, the fallback value is an empty dictionary.  This class extends from `dict` with additional synchronized features (see below)

* ListDatabase(_filename_, _default_=`None`)

    Constructs a new `ListDatabase` object, suitable for accessing a .json file with list-like structure. _filename_ is the .json file to open and _default_ is the fallback value if the file is not found. If _default_ is `None`, the fallback value is an empty list.  This class extends from `list` with additional synchronized features (see below)

    * update(_data_)
        
        Since assigning a new value to the `ListDatabase` will override it, use `update` to replace all the values in the list with the values in the iterable _data_. Note that other methods like `.append` and `.pop` work as expected

##### Synchronous features

Both `Database` and `ListDatabase` support these methods which are used to ensure synchronized access to the underlying files

* `__aenter__` and `__aexit__`

   Both database types can, and should, be used as asynchronous context managers (`aync with`).  When entering the context, they lock the underlying file (using `asyncio.Lock` primatives) ensuring that no other coroutines can access the same file until the context exits. `__aenter__` returns the `Database` or `ListDatabase` which can be bound to the `as` clause of the `async with` expression.  When exiting the context, the locks are released, allowing other coroutines to access the file. Changes to the object must be saved explicitly by calling `.save()` or `.save_to()` within the context

* save()

    Saves the underlying dictionary or list to the filename used in the constructor

* save_to(_filename_)

    Similar to `.save()` except that the data is saved to the specified _filename_ instead of the original filename from the constructor

**NOTE:** Do not assign to a database object, as doing so will overwrite the object. Use appropriate methods on the object itself to replace all values with those of another object.

**NOTE:** These objects use `asyncio.Lock`, which is **not** reentrant. If you enter a `Database` or `ListDatabase` context then either enter a new database context of the same filename or `await` a coroutine that does, you will block indefinitely. Always make sure to exit the context before `await`ing coroutines which use the same files

##### Examples

```python
async with Database('game.json') as state:
    #modify state
    state.save()
```

This will block until 'game.json' is not locked (while allowing other coroutines to run during the blocked period), then acquire the lock, load the file, and return the `dict`-like `Database` as _state_. Within the context, _state_ can be used like a dictionary, then saved when changed. When the context exits, even for an exception, the lock is released, allowing other coroutines waiting on 'game.json' to run

```python
async with ListDatabase('parties.json') as parties:
    #modify parties
    parties.save()
```

This is the same as the above example, except _parties_ will be a `list`-like `ListDatabase` object


### Non-synchronized access

* load_db(_filename_, _default_=`None`)

    This is available for convenience. It loads a json file specified by _filename_ and returns it. _default_ specifies the fallback object to return if the file cannot be found. If _default_ is `None`, it returns an empty dictionary. This method ignores locks on files from `Database` and `ListDatabase` objects, so it is not recommended unless necessary

* save_db(_data_, _filename_)

    Dumps _data_ to _filename_ using `json.dump`

# Message interpolation

All messages sent are passed through some form of `Interpolator` object. The intention is to avoid hard-coding references into the bot, such as the bot's name, id, or channel names.  Strings matched by the interpolator are replaced by appropriate values. Additionally the `send_message` coroutine checks for broken mentions in messages as part of interpolation.

By default, the interpolated strings are:
* $NAME : Replaced with the bot's username
* $MENTION : Replaced with the bot's mention
* $FULLNAME : Replaced with the bot's full name (username#discriminator)
* $ID : Replaced with the bot's ID
* $NICK : Replaced with the bot's nickname (or username if a nickname is not set)
* $CHANNEL : Replaced by the name of the current channel, a comma separated list of members if the channel is a DM, or "<Unknown Channel>" if the channel cannot be parsed
* $! and $PREFIX : Replaced with the bot's currently configured command prefix

With 0 configuration, these strings can be dropped into messages sent anywhere in the bot to ensure the output from commands and tasks always stays consistent with the bot's configuration. Additionally, the docstrings of command handlers (since they become the command's help text) can contain interpolation variables
