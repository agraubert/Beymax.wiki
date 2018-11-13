# Overwatch

This sub-bot adds utilities for tracking competitive rank within the current overwatch season. To enable this suite, call `EnableOverwatch` on a `CoreBot` or pass `EnableOverwatch` to `CoreBot.EnableAll`

## Commands

* !owupdate : Manually triggers a stats update

* !ow \<Battle tag\> : Tracks the user's stats based on the given battle tag

    Saves the given battle tag for the user. During competitive seasons, the user's competitive rank will be tracked based on the given battle tag

* !_owinit \<end date MM/DD/YYYY\> : Starts a new competitive season

    Currently there is no good way to automatically detect the start or end of a season. This manually triggers a new season (resetting previous ranks) and sets it to automatically end on the given date

## Tasks

* Every hour, during a competitive season, the bot queries the Overwatch API to fetch the current competitive rank for all users being tracked.

    Users which have increased in rank since the last check are congratulated in general

## Event Subscriptions
* This suite adds a subscriber to `ow_season_end` which takes the following arguments:
    * The event name, 'ow_season_end'

    This is dispatched at the end of the current season. A final check is made for each tracked user, and every user's final rank is posted in general (from lowest to highest rank).