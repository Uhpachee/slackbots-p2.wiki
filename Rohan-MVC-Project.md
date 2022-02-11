Design Section:

Creating a new game that emulates Pac-man.

**Adding search function and categorizing function on the database.**

Algorithm and CPU implementation of Wordle game coded by Kian.

Why I chose this Idea: I am interested in using my understanding of loops and iterating through data to create an algorithm for a game I enjoy playing.



Break-down of Game/Design:

![image](https://user-images.githubusercontent.com/89210808/153578575-906b3194-fc05-4b45-9287-1d851996e5b4.png)

Creating an algorithm that attempts to guess the statistically best words in the wordle game implemented in our website for the user to compete against.

Have ranging difficulty where the CPU might choose the 2nd or 3rd best option calculated rather than the 1st best option

Attempt the hardest difficulty to guess the word consistently in 4 guesses or less.

**Code Plan:** 

Phase 1: (developing the algorithm for guessing)
Create LinkedList filled with the vocabulary of five-letter words, and create methods with conditional loops which choose words to guess with the best possible opportunity for success.

Have the correct words running on the terminal and manually check-in Kian's running wordle website whether the CPU can guess the words.


Phase 2: Introduce difficulty levels and Object-oriented implementation

Introduce inheritance where each difficulty is a child class with methods that specifically choose words based on easiness level and the parent class defines all abstract methods(which will be overwritten) and variables.

Check whether each difficulty consistently guesses the words based on their level. Must be less than 6 tries.

Phase 3: Connect algorithm to Kian's wordle game

Create HTML form action which runs the program when wordle runs. Create UI requirements for aesthetically pleasing Player vs CPU experience.

MVC components

How Idea fits into Project:

Creates a nuance to other student-made games in our gaming website where the user can play against someone. We already have a wordle game running in our code.








