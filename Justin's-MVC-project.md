For my MVC project, I will be implementing the Coin Game as an interactive game that a visitor to our website can play.

**Design**: The Coin Game will be a 1 or 2 player game that invokes the Coin Game rules from our FRQ 4. If the user decides that they want it to be single player, then they will play against a computer which plays its moves based off of RNG. If they decide that they want to play in multiplayer mode, then two users can battle head to head, each making their own moves. 

At the beginning of each round, the user inputs how many coins they want to bet on the current round - 1, 2, or 3. Coins are then awarded to each player according to the following rules.

Same rule: If both players spend the same number of coins, player 2 gains 1 coin.

Off-by-one rule: If the players do not spend the same number of coins and the positive difference between the number of coins spent by the two players is 1, player 2 is awarded 1 coin.

Off-by-two rule: If the players do not spend the same number of coins and the positive difference between the number of coins spent by the two players is 2, player 1 is awarded 2 coins.


**Code Plan**: I will be implementing the concepts of Model, View and Control in my code plan. 

Model: my model will be the java classes that I write that set the rules and regulations for the Coin Game. This will include a main class CoinGame that creates a new instance of a game, with methods and variables that move the game from round to round and take into account user input to decide what happens for each round.

View: This will be the HTML code that creates the website on the frontend. I will use CSS and HTML to make the page as aesthetically pleasing as possible so that it looks as professional as possible. I will be passing values of outcomes and results from the backend to this frontend to display to the user, and I will be passing back user inputted values from the frontend to the backend. This includes a box to enter how many coins the user wants to bet, a continuous log showing the events of the game round by round, and a result box that shows the result of each round.

Control: This will be the Controller that connects the backend Model to the frontend View. Here is where all the action takes place: instances of Coin Game will be defined, and based on what the user inputs, certain methods will be run to progress the game.


**How idea fits into project**: Our project is coolermathgames, and it's purpose is to provide users a one-stop shop to play video games online. The Coin Game fits with the theme as it is a single player and multiplayer game that the user can play.