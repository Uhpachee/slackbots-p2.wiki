### MVC plan name
2 player 3x3 tic tac toe

### Idea
I'm going to have an arraylist on the front end to capture all the different x's and circles. Every time someone enters a point on the board, a marker shows up there, depending on what turn it is. Every even turn enters a circle and every odd turn enters a square since the game is 2 player. its 3 to win so each marker counts as 1 and 3 in  row, either hortizontal, vertical, and diagonal, is going to win the game. Either player 1 or 2 will win.

### Code Plan
phase 1 - create a method allowing users to interact with a certain point on the map. I'm going to have 9 different buttons with POST on each form submit so they can access each point and enter either a square or circle for each box

phase 2 - create code that allows the front end to display the x's and circles of the back end where the user enters it. Markers should not disappear so I'm going to use the SQL database

phase 3 - create java class to figure out a method that allows the code determine if there are 3 in a row. If there are 3 in a row in any pattern, then the java code will find out if a player has won the game or not

![image](https://user-images.githubusercontent.com/72948731/153642493-535b8f0f-1d26-43b9-9fcf-60ed62714480.png)

![image](https://user-images.githubusercontent.com/72948731/153649340-1c3c80ab-193a-4678-9786-c0b5d8c4e249.png)

