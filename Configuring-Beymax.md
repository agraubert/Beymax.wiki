# Configuration

The bot reads its configuration from `config.yml` in the same directory where python is running.  Below is a list of configurations, what they do, and recommendations for use

* `channels`: 
    
    This is used to refine what the actual channels are on your server that the channel references refer to. Channel references are short names that the bot uses to reference channels on your server that should be used for each suite.  You can check the pages on the right for the suites you're using to see if they define any channel references. You simply set the name of a reference to be the name or id of an actual channel on your server that it should refer to.

```yaml
channels:
  general: general
  bugs: 12345678
```

Using this configuration, references to `general` in the bot would refer to the channel named 'general' on your server, and references to `bugs` in the bot would refer to the channel with the id '12345678' on your server. If you're not sure how to get a channel ID, you can use the `!idof` command to get ids of various things in your server

* `primary_server`: 

    This is the most important setting. The recommended usage of Beymax is that it only belongs to one server at a time. Inviting your bot to multiple servers is possible, but neither recommended nor supported. In 'primary server' mode, your bot can only belong to one server, but this also allows your users to send commands to your bot via a DM.  To enable 'primary server' mode, set `primary_server` to the id of the primary server.

```yaml
primary_server: 12345678
```

Using this configuration, the primary server would be the server with the id '12345678'. The next time your bot starts, it would leave all servers which are not the primary server, and would automatically leave additional servers if it joins them. When enabled, users may use commands via DM with your bot

* `ignore_role`:

    This should be the name or the id of a role in your server which is granted to `!ignore`d users.  This role should have a bare minimum permissions.

* `bug_role`:

    This should be the name or the id of a role in your server which gets mentioned whenever users open a new issue with `!bug`.

* `party_category`:

    If your server does not use channel categories, you can skip this configuration. This should be set to the name or id of a channel category which should be used for temporary voice channels created by the `!party` command

```yaml
party_category: Voice Channels
```

Using this configuration, parties would be placed in the same category as the voice channels of the server

* `use_shlex`:

    **Warning:** This is an experimental setting. It is officially supported but may result in unexpected behavior in some commands.  If this is enabled, commands use pythons `shlex` module to split words in a message. Effectively, this means that quotations can be used to group words into a single argument even if there is whitespace inside.

```yaml
use_shlex: true
```

Using this configuration, the `!poll` command could be used like `!poll "This is the poll title" "This is the first option"` instead of the default `!poll This is the poll title | This is the first option`

* `disable_delimiters`:

    This is only used if `use_shlex` is enabled. It is recommended that you enable this setting if `use_shlex` is also enabled.  This prevents commands from using custom delimiters when shlex parsing is enabled. By default, delimiter usage is as follows:
    * If `use_shlex` is disabled, use the command's preferred delimiter (which defaults to whitespace if not set by the command)
    * If the delimiter is specified but not present in the command, or if `disable_delimiters` is enabled, the command is split by the `shlex` parser
    * Otherwise, the command is split using the command's preferred delimiter

    In other words, `disable_delimiters` would prevent splitting a poll command using pipes even if the command contains pipes.

* `prefix`:

    This is the prefix for all commands. A message is recognized as a command if the first word starts with this prefix and is registered using `@bot.add_command`. This defaults to "!"

```yaml
prefix: \
```

Using this configuration, commands would start with `\` instead of `!`. For example: `\poll` instead of `!poll`

* `name`:

    This can be used to change the bot's username. During startup, if this value is not the same as the bot's current name, it changes it's name in Discord. There is no other way to change the bot's username

* `send_traces`:

    If this is enabled, any exceptions raised by commands and some other internal errors will be logged to the bugs channel.  We recommend enabling this if you are using the Beymax framework as it is very useful for logging bugs, and disabling it otherwise