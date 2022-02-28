For my MVC project, I am going to be creating a rock, paper, scissors game (to start) as an interactive game with points. I definitely will be adding more games on top of that to practice my java skills and MVC skills.

![Image](https://miro.medium.com/max/800/1*8du96SQUQ0NlWmWvVu20Zw.png)

**Design**: The rock, paper, scissors game will be a 1 player game which follows the same rule as the regular game. They will be playing against a CPU. The entire game is based off a random generator while the player gets to choose which option they would like to use. 

At the beginning of the round, the user types in "rock", "paper", or "scissors." The CPU will go through the random number generator and select one of the 3 options.

There will have to be some kind of process that checks if the player or the CPU won, without having to do like 9 different if statements. 

**Code Plan**: I will be implementing the concepts of Model, View, and Control.

Model: The model will be through the java classes that will set up the points, variables, options, and win conditions. First, we will have a main class that just runs the whole project and lets us run multiple parts of the program. This will store all the variables and include all the necessary components. We also have the win condition function to check if they win and the whole random number generator for the CPU and receiving the user input. 

View: This will be the HTML code that creates the website on the front end. First, I will just include some input places and a button that will run through the program. I will also add images for the rock, paper, and scissors to make the game more engaging. I will use CSS and HTML to make the page as aesthetically pleasing as possible so that it looks as professional as possible. I will be passing the user inputted values back into the backend and run through the process and send it back to the front end to display the value calculated. The outputs would be the points and the message that stated if you won or not. 

Control: This will be the Controller that connects the backend Model to the frontend View. This is where the getters and setters take place and function. It will allow me to take in the user input for rock, paper, or scissor and send it through the backend. Then, it will go through the win condition and send the output back to the frontend, where the website will tell you if you won or not.

**How idea fits into project**: Our project is coolermathgames. It's purpose is to show some games on a leaderboard and give some ideas about that. Also, it is a game hub where people can quickly play some short and fun games online. This game fits into as a single player game, just like what our website is supposed to be about. 

**Phases**

Phase 1 - Set up all the backend and finish the algorithms and make the game actually working. 

Phase 2 - Start working the controllers and MVC to try and get the game onto the website with working frontend

Phase 3 - Finish up with final touches and make the CSS look delicious