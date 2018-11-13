# Birthdays

This sub-bot adds utilities for mentioning users when it is their birthday. You can enable this suite by calling `EnableBirthdays` on a `CoreBot` or passing `EnableBirthdays` to `CoreBot.EnableAll`

## Commands

* !birthday \<Your birthday\> : Sets the issuer's birthday to the specified date

    The birthday must be given in MM/DD/YYYY format. Then, every year, the bot will post a mention to the general channel on the issuer's birthday.

## Tasks

* Every 12 hours, the bot checks for any user's birthdays and sends a message to general if there are any

**NOTE:** Checking for birthdays is relative to the timezone of the computer which hosts the bot. This can result in birthday messages being posted early/late depending on where you are relative to the bot