# Parties

This sub-bot adds utilities for creating and managing temporary voice channels (parties).  You can enable this suite by calling `EnableParties` on a `CoreBot` or by passing `EnableParties` to a `CoreBot.EnableAll`.

## Commands

* !party [name] : Creates a new party (name optional).

    The party will be created as a new Voice Channel (with the user-provided name, or an auto-generated one). The party will have the same permissions as the text-channel where the command was issued, with the following changes:
    * The bot and the command user will both have full control over the channel
    * To be able to connect to the channel, users must have permissions to read messages from the text channel where the command was used
    * To be able to speak in the channel, users must have permissions to send messages from the text channel where the command was used
    * To be able to server-mute or server-deafen other users, a user must have permissions to delete messages from the text channel where the command was used

    A user can only have one party active at a time (the bot will prompt to delete an existing party if a user attempts to create a second one). Parties are deleted when the creator uses the `!disband` command, or automatically when the channel is empty and has been open for more than 24 hours

* !disband : Disbands the user's party

## Tasks

* Every 10 minutes, the bot checks for and deletes parties where:

    * The party was created more than 24 hours ago
    * There are no users in the party