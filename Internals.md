#Internals

Some design internals:

![](images/top_level.png)

Main components of the DeCore:
- Engine - is a game "manager": it keeps players, cards, knows all game rules, invokes players to make move etc
- Player - the interface is a player definition. Defined the way which is not allowed illegal moves, making moves with wrong cards(which already left, for example). The implementation is "passive" and invoked by the Engine
- GameObserver - interface which denotes game flow observer from external point of view, so it can see how much cards has any player (but not what exactly cards), it can see how much cards left in the deck (but not what cards left) etc



