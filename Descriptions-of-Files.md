# Files
1.	**DeploymentController** – Controls the players actions during the deployment phase.
2.	**DiscoveryController** – Handle the battle phase. 
3.	**EndingGameController** – This is responsible for managing the interactions at the end of a game.
4.	**GameController** – This is responsible for controlling the game, managing user input, and displaying the current state of the game. 
5.	**GameLogic** – Represent the logical display of the game. 
6.	**GameResources** – Represent the resources and assets of the game.
7.	**GameState** – Represent the state of the Battleship game play and this is used to control the actions and view displayed to the player.
8.	**HighScoreController** – Controls displaying and collecting high score data. 
9.	**MenuController** – Handles the drawing and user interactions from the menus in the game. These includes the main menu, game menu, and the settings menu.
10.	**UtilityFunctions** – This includes a few utility methods for drawing and interacting with the mouse.

# Model
1.	**AIHardPlayer** – An advanced type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed, it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiples ships. Then will try to destroy all around the tiles that have been hit. 
2.	**AIMediumPlayer** – A type of player where it will try and destroy a ship of it has found a ship.
3.	**AIOption** – This shows the different AI levels. 
4.	**AIPlayer** – A type of player that can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles. 
5.	**AttackResult** – Gives the result after a shot has been made.
6.	**BattleShipsGame** – Controls the big part of the game. This will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed. 
7.	**Direction** – The directions the ship can be oriented. 
8.	**ISeaGrid** – Defines the read only interface of a Grid. This allows each player to see and attack their opponents grid. 
9.	**Player** – This has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. 
10.	**ResultOfAttack** – Represent the result of an attack. 
11.	**SeaGrid** – The Grid upon which the ships are deployed. 
12.	**SeaGridAdapter** – This allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
13.	**Ship** – Represent the details about itself (Ship name, Size, Number of hits taken, etc).
14.	**ShipName** – Represent the names of all the ships in the game.  
15.	**Tile** – This knows its location on the grid, if it’s a ship and if it has been shot before. 
16.	**TileView** – Represent the values that are visible for a given tile. 

