# Building Game Systems

**This page contains documentation for the Beymax framework.** If you're making a bot using the pre-made suites and looking for documentation of the various commands, you're in the wrong place. Checkout one of the sub-bots listed on the right

Just like the rest of the bot, the game system was designed with extensibility in mind. Currently there are two game systems premade. You can build your own and enable them by adding the Class to the list of systems near the top of `bots/games.py`

Game Systems are classes which must derive from `bots.game_systems.GameSystem`. Additionally, for more complex games, you may derive from `bots.game_systems.PhasedGame`, which derives from `GameSystem`.

Once you've fully implemented your game system, you can enable it by modifying `bots/games.py` and adding the **class** (not an instance) to the `SYSTEMS` array near the top of the file.  Right now, that array looks like:
`SYSTEMS = [StorySystem, PokerSystem]` because those are the only two implementations

## Stateless games

If your game is stateless (input from players is always handled the same way) or the state is stored external to the python code, you should derive from `GameSystem`. This is the root class and defines a minimal set of functions that your class must implement to respond to events from the bot.

If you derive from `GameSystem` here is the API you must implement

##### API

* GameSystem(_self_, _bot_, _game_) _(Constructor)_

    The constructor takes two arguments. The `CoreBot` object representing your discord bot, and the name of the game being played. You do not need to override the constructor, but if you do, you must call `super()` to initialize the `GameSystem`. _bot_ and _game_ are available as attributes on the system as `GameSystem.bot` and `GameSystem.game`. Any exceptions raised by this coroutine will immediately end the game **without** running the `on_end` handler

* GameSystem.games(_cls_) _(Classmethod)_

    This classmethod is expected to return a list of strings, representing the list of games supported by your system. While not implementing this method will not raise an exception, it will prevent it from being used as no games will be listed as supported by your system

* GameSystem.restore(_cls_, _bot_, _game_): _(Classmethod, Coroutine)_

    **Required**. Your class must implement this asynchronous coroutine. It takes the same arguments as the constructor and is expected to return a fully constructed `GameSystem` which has been restored to a previously saved state. This is used to resume a game after it has been interrupted by a bot restart. You are expected to save the game data to a file periodically so that the game state can be resumed with minimal loss after the bot restarts. Any exceptions raised by this coroutine will immediately end the game **without** running the `on_end` handler

* GameSystem.is_playing(_self_, _user_):

    Expected to return True if the given _user_ is a player of the current game. You are not required to override this method, but the default behavior is to return False for all users

* GameSystem.played: _(Property, Readonly)_

    This property returns `True` if the game considers that it has been played (for the purposes of refunds). You should override this property based on how your game works. It should return `True` if the game has been played at all (a single round was started or a command was issued to a text adventure). By default it will always return `False`

* GameSystem.on_init(_self_): _(Coroutine)_

    This is dispatched unconditionally after an instance is initialized. Use this as an extension of the constructor where any asynchronous setup must be performed. Any exceptions raised by this coroutine will immediately end the game **without** running the `on_end` handler

* GameSystem.on_start(_self_, _user_): _(Coroutine)_

    This is dispatched after `on_init` only if this is a new game. Use `on_restore` for handling startup when restoring a game. _user_ is the User object who is the host of the game. Any exceptions raised by this coroutine will immediately end the game **without** running the `on_end` handler

* GameSystem.on_restore(_self_, _user_): _(Coroutine)_

    This is dispatched after `on_init` only if this game is being restored. Use `on_init` for handling startup when starting a new game. _user_ is the User object who is the host of the game. Any exceptions raised by this coroutine will immediately end the game **without** running the `on_end` handler

* GameSystem.on_ready(_self_): _(Coroutine)_

    This is dispatched after either `on_start` or `on_restore`. After this coroutine finishes, the system is expected to be fully initialized and ready to respond to user-generated events. Any exceptions raised by this coroutine will immediately end the game **without** running the `on_end` handler

* GameSystem.on_join(_self_, _user_): _(Coroutine)_

    **Required**. This is dispatched when a user requests to join the game, using `!join`. After this runs, the user is assumed to be playing, and `is_playing()` _should_ (but is not required to) return True for the user. However, if you do not wish to allow users to join the game, raise a `bots.game_systems.base.JoinLeaveProhibited` exception to indicate that the _user_ was denied joining the game. Do not worry about invites or the `!invite`, `!join`, and `!leave` commands. Those are all handled externally by the bot

* GameSystem.on_leave(_self_, _user_): _(Coroutine)_

    **Required**. This is dispatched when a user who is playing the game requests to leave, using `!leave`. After this runs, the user is assumed to not be playing, and `is_playing()` _should_ (but is not required to) return False for the user.  However, if you do not wish to allow users to leave the game, raise a `bots.game_systems.base.JoinLeaveProhibited` exception to indicate that the _user_ was denied leaving the game. Do not worry about invites or the `!invite`, `!join`, and `!leave` commands. Those are all handled externally by the bot

* GameSystem.on_input(_self_, _user_, _channel_, _message_): _(Coroutine)_

    **Required**. This is dispatched when a user who is playing the game (as determined by `is_playing`) sends a non-command message in the games channel.  This is expected to respond to the user's input and post meaningful output back to the games channel.  If this coroutine raises a `bots.game_systems.base.GameEndException` the game will be assumed to be in an invalid and irrecoverable state, and will be ended immediately. Any other exceptions will not interrupt the game.

* GameSystem.on_check(_self_): _(Coroutine)_

    This is run every 30 minutes when the game state is checked by the bot. You are not required or expected to do anything in this coroutine, but you may use it if your game requires tasks to be run periodically. If this coroutine raises a `bots.game_systems.base.GameEndException` the game will be assumed to be in an invalid and irrecoverable state, and will be ended immediately. Any other exceptions will not interrupt the game.

* GameSystem.on_end(_self_): _(Coroutine)_

    **Required**.  This coroutine is run when the game ends cleanly. If the game was not played (determined by the `.played` property) or ended uncleanly (by raising a `GameEndException`) this will not run. You can expect the game to be in a valid state at this point. You are expected to accomplish the following tasks during this event, if your game does not have a more appropriate time to do so:
    * Pay XP and Tokens to all players. You are free to determine the amounts, but try to keep in line with other games
    * Determine the highest score of the players, and then dispatch the `score` event using `self.bot.dispatch` with the Player, game, and score as arguments. This informs the highscore system of the new highscore for the game
    * Post any end-of-game messages

* GameSystem.on_cleanup(_self_): _(Coroutine)_

    This is run unconditionally after a game ends. This is responsible for cleaning up any save-game data and otherwise removing any data that the game left behind. This should not assume a clean game state as it gets run even if the game ended due to an internal error

## Stateful games

If your game is more complicated than can be handled by the default `GameSystem`, especially if your game involves turns, use a `bots.game_systems.base.PhasedGame`

A `PhasedGame` extends a `GameSystem` by adding the concept of `Phase`s. The `PhasedGame` is expected to implement the base features, like startup and restoring, while handling of user input, joins, and leaves is delegated to the active `Phase`.  You are not required to use `Phases`, such as if your game is simply turn-based without distinct game phases. In that case, you may use the default event handlers.

##### API

* PhasedGame(_self_, _bot_, _game_, _\*\*phases_): _(Constructor)_

    You are not required to override the constructor, but if you do, you must use `super()` with these arguments to properly initialize the `PhasedGame`. In addition to the _bot_ and _game_ attributes from the base class `GameSystem`, `PhasedGame`s also have the following attributes:
    * `active_phase` : The current active game `Phase` or None
    * `phase_map` : The unpacked _phases_ keyword argument dictionary mapping phase names to `Phase` classes or objects
    * `players` : A list of User objects who are playing the game, not including deferred join or leave events

    If any phase is registered for default (`default=SomePhase`), it is activated when an event is encountered (input, join, or leave) without any active phase. If no default phase is registered, the default handlers are used (`on_default_input`, `on_default_join`, `on_default_leave`)

* PhasedGame.is_playing(_self_, _user_):
    
    This overrides the default behavior of `GameSystem`. Now the function returns True if the _user_ appears in the `PhasedGame.players` list. You may override this, but there is no need unless you're overriding the behavior that manages the players list

* PhasedGame.enter_phase(_self_, _phase_): _(Coroutine)_

    Use this coroutine to change the current phase. _phase_ may be a string in the `PhasedGame.phase_map`, a `Phase` class, or a `Phase` instance. It is recommended that you **do not** override this coroutine

* PhasedGame.on_before_main(_self_): _(Coroutine)_

    Override this coroutine if you wish to perform any tasks before the first game phase is activated (including the default phase, if any).

* PhasedGame.on_after_main(_self_): _(Coroutine)_

    Override this coroutine if you wish to perform any tasks after the last game phase is deactivated. This is only dispatched if the following conditions are met
    * There was a phase active when the game ended
    * The game was ended by dispatching the global `endgame` event, and not by raising a `GameEndException`

* PhasedGame.on_input(_self_, _user_, _channel_, _message_): _(Coroutine)_

    **Do not** override this method. This handles user input and forwards it to the active phase, if any. Your phases should define the appropriate input handlers. To handle input when no phase is active, use `on_default_input`

* PhasedGame.on_default_input(_self_, _user_, _channel_, _message_): _(Coroutine)_

    Called when a user sends a message without an active phase.

* PhasedGame.on_join(_self_, _user_): _(Coroutine)_

    **Do not** override this method. This handles users joining the game and forwards it to the active phase, if any. Your phases should define the appropriate join handlers.  To handle joins when no phase is active, use `on_default_join`

* PhasedGame.on_default_join(_self_, _user_): _(Coroutine)_

   Called when a user attempts to join the game without an active phase. If you wish to defer the join until the next phase is activated, return False. The user will not be considered as a player until a phase's `on_join` returns True. If you wish to deny the join entirely, raise `JoinLeaveProhibited`. Otherwise, if you wish to accept the join request, return True. Do not add the player to the player list. It will be added automatically if this coroutine returns True

* PhasedGame.on_leave(_self_, _user_): _(Coroutine)_

    **Do not** override this method. This handles users leaving the game and forwards it to the active phase, if any. Your phases should define the appropriate leave handlers.  To handle leaves when no phase is active, use `on_default_leave`

* PhasedGame.on_default_leave(_self_, _user_): _(Coroutine)_

   Called when a user attempts to leave the game without an active phase. If you wish to defer the leave until the next phase is activated, return False. The user will not be considered as a player until a phase's `on_leave` returns True. If you wish to deny the leave entirely, raise `JoinLeaveProhibited`. Otherwise, if you wish to accept the leave request, return True. Do not remove the player from the players list. It will be removed automatically if this coroutine returns True

**Note:** with a `PhasedGame` you are only required to implement the `games` classmethod, the `restore` class coroutine, the `played` property, and the `on_end` coroutine. The other required coroutines are handled by the `PhasedGame` implementation and should be implemented using the `on_default` handlers, or by the game's `Phase`s. 

### Phases

`PhasedGames` rely on phases to handle input, join, and leave events with different logic for different phases of the game

Implement your own phases, deriving from `Phase` and add them as keyword arguments to the constructor of a `PhasedGame` to make them available to the game.

##### API

* Phase(_self_, _bot_, _game_): _(Constructor)_

    This sets the `bot` and `game` attributes of the Phase to be _bot_ and _game_, which are the `CoreBot` and `PhasedGame` respectively. This also sets the `turn` attribute (which represents the current player's turn) to `None`.  It is allowed, but not recommended to override this method. It is recommended that setup for the phase be added in the `before_phase` coroutine

* Phase.before_phase(_self_): _(Coroutine)_

    This coroutine is run when the phase is activated

* Phase.after_phase(_self_): _(Coroutine)_

    This coroutine is run when the phase is deactivated just before a transition to a new phase

* Phase.set_player(_self_, _user_): _(Coroutine)_

    **Do not** override this coroutine. This coroutine sets the current turn player to the given _user_. To handle changing players, use `next_turn` which is run when `set_player` is called on a _user_ instead of `None`. If _user_ is `None`, turn order is not enforced.

* Phase.next_turn(_self_, _new_, _old_): _(Coroutine)_

    This coroutine is run every time `set_player` is called on a user object instead of `None`. _new_ will be the player whose turn is about to start and _old_ will be the current turn player (still equal to `Phase.turn`).

* Phase.on_input(_self_, _user_, _channel_, _message_): _(Coroutine)_

    **Do not** override this coroutine. This is run when any player of the game sends a message to the games channel. To handle arbitrary input from any player, use `on_any_input`. To handle input from the turn player only, use `on_turn_input`

* Phase.on_any_input(_self_, _user_, _channel_, _message_): _(Coroutine)_

    Use to handle input from any player in the game, regardless of whose turn it is. This is run as soon as input is received, before running `on_turn_input`, if applicable

* Phase.on_turn_input(_self_, _user_, _channel_, _message_): _(Coroutine)_

    Use to handle input from the turn player only. By using this coroutine, you do not need to worry about routing messages appropriately based on the turn

* Phase.on_join(_self_, _user_): _(Coroutine)_

    Called when a player attempts to join the game. If you wish to allow the player to join, return True. To defer the player from joining until the next phase, return False. After the next phase activates, it's `on_join` will be called with the list of deferred players to check if it will allow them to join (which can defer to the next phase). To deny joining entirely, raise a `JoinLeaveProhibited` exception. Do not add the player to the `self.game.players` list. It will be added automatically if this coroutine returns True

* Phase.on_leave(_self_, _user_): _(Coroutine)_

    Called when a player attempts to leave the game. If you wish to allow the player to leave, return True. To defer the player from leaving until the next phase, return False. After the next phase activates, it's `on_leave` will be called with the list of deferred players to check if it will allow them to leave (which can defer to the next phase). To deny leaving entirely, raise a `JoinLeaveProhibited` exception. Do not remove the player from the `self.game.players` list. It will be removed automatically if this coroutine returns True

## Examples

To see an example of a stateless game using `GameSystem`, see the story system, `bots.game_systems.story`.

To see an example of a stateful game, using `PhasedGame`, see the poker system, `bots.game_systems.poker`.