# Bot

Beymax started as a bot for our own discord server, and while it evolved into a framework for building other bots, it remains a fully functional, premade discord bot. As we develop Beymax, we strive to make it more appealing and easier to use to developers and end-users alike. With just a bit of configuration, you should be able to get your own instance of Beymax up and running without too much hassle.

Baymax contains a set of individual suites of features which can be turned on and off to meet your needs. For help using each individual suite, click on one of the sub-bots on the right.

The starting point is `main.py`, where we have the reference implementation of Beymax. This is the actual live code we use on our own server and serves as an example for your own instance. In this guide we will break down how  `main.py` works, and how to get it so Beymax has all the features you want for your server. For the technical setup requirements, see `INSTALL.md` in the root folder.

1. Square 1: Creating the bot
  You'll notice one of the lines simply contains `beymax = CoreBot()`. This line instantiates the framework, and gets it ready to go.

2. Select premade features
  Skip over some of the code to find the part that looks like a list of `Enable___`:
  ```python
    beymax.EnableAll(
        EnableUtils,
        EnableBirthday,
        EnableBugs,
        EnableHelp,
        EnableOverwatch,
        EnableParties,
        EnablePolls,
        EnableCash
    )
  ```
  Each of these lines enables a specific set of features for Beymax. If there are any you wish to disable, you can delete the line that lists them. We recommend keeping `EnableHelp` as the help system is useful for assisting your users with different commands

3. Set your configuration
  See the [Configuration](https://github.com/agraubert/Beymax/wiki/Configuring-Beymax) page to set up `config.yml` so Beymax works the way you want
4. Set your permissions
  See the [Permissions](https://github.com/agraubert/Beymax/wiki/Permissions) page to set up `permissions.yml` so Beymax works the way you want
5. Set your token
  See the `INSTALL.md` file for instructions on setting up a bot account. Then create a file called `token.txt` which contains your bot's token (and nothing else).