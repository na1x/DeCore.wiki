#Internals

_Please note:_
- _the page is targeted to engine developers and barely usable for the library users;_
- _the provided information soon or later will obsolete, in the case please see code comments for actual information._

Some design internals:

![](images/top_level.png)

Main components of the DeCore:
- Engine - is a game "manager": it keeps players, cards(deck and players'), knows all game rules/current game state, invokes players to make move.
- GameObserver - interface which denotes game flow observer from external point of view, so it can see how many cards any player has(but not what exactly cards), it can see how much cards left in the deck (but not what cards left).
- Player - the interface is a player definition. Defined the way which is not allowed illegal moves, making moves with wrong cards(which already left, for example). The implementation is "passive" and invoked by the Engine. Each player implements GameObserver so the player can track game process same way as human player in real game can do. Any player is to be identified by PlayerId, its implementation intentionally is hidden from the players.

Other:
- CardSet - is a bunch of game cards ordered as vector.
- Round - Engine's current game round: keeps current players (attackers and defender), table cards.
