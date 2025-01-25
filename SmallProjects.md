# Small Projects

This page contains descriptions and explanations of the code found within the SmallProjects folder. 

Currently, there are 2 projects:

* Number Guessing Game
* Task Tracker


## Number Guessing Game

A simple Command line game based on guessing a random number between 1-100.

When starting the game, the user will presented with 3 options for difficulty:

* Easy (10 guesses)
* Medium (5 guesses)
* Hard (3 guesses)

To select the difficulty, the user provides a number between 1-3 (1 being Easy, and 3 being Hard)

The user has the allotted amount of guesses to try and figure out what the random number is, with each guess being given the information of being larger or smaller than the random number

### How it works

To begin, we include 2 libraries for simple input and output, alongside the C++ standard library in order to get the rand() function

After that, we provide a large chuck of text explaining the game and prompting the user to select their difficulty, an input 1-3. This is run through a switch case statement that allots the number of guessing to a variable 'gct'. The value (1-3) for the difficulty is now no longer needed, and so the variable storing that information will be replaced with the random number

The game itself now begins in a forever loop, which allows the game to continuously run until the user decides to quit (or something messes up). I assume there is a safer way of going about doing this, however this seemed to provide a simple and efficient ability for continuous looping. With each guess, there are 2 if statements, and a base case of guessing the correct answer (i.e if the guess is not greater than or less than the random number, it has to be the random number). The guess count is decremented by 1, and a variable 'i' is stored to count the amount of guesses the user took