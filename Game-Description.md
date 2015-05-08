##Game Description
The game is a Rogue-like-like game, though in its current state the game is simple.
In future production it is hoped to create something that is more Rogue-like-like.

###Menu State
* When starting the game, the users are prompted to join the game and select their colours.

###Game State
* When the game starts the users find themselves in a square arena where waves of enemies will spawn.
* After clearing a wave a new one will spawn. 
* Upon killing an enemy gold will be dropped which can be used in the shop. Gold is picked up by moving over it. 
* Each player has his own individual gold amount.
* Each player has his own UI corresponding to his player colour.
* Each UI will show gold amount, health and current level, for the individual player.
* Current goal in the game is to survive

###Shop State
* The shop is entered by having all players move on top of the purple shop icon and wait a few seconds.
* In the shop each player will get his own list of items and prices.
* The lists will correspond to the individual player colour. The shop is exited by a player choosing the done button and waiting a few seconds.
* Buying an item takes two button presses, since pressing once will prompt a "Buy this item?" message.
* If the player does not have enough gold then his gold amount will shortly flash red.