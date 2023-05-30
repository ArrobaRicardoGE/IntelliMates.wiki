# Snake Game
The implementation of the 'world controller' of the snake game uses the Game backend libraries to spawn up to 4 players and in a turn based manner communicate with each process.

## Game initialization. 
Initialization is done from a text file.
This file must have the next format, line by line
- number of rows, and number of columns
- number of players
- a matrix of rows*columns with the following values
-- 0 if the cell is empty
-- [a00b] representing that the 'b' block of player 'a' is there. The head block is always [a001], (for example the head of the second player would be [2001]
- Then for each row and column, a line with 4 numbers. Each number represents wether there is a wall to the Down, Left, Up, Right, in that order

## Game results. 
Game results are in a text file, and will have the following format.
First line the number of turns, and the number of players


then for each turn, there are x+1 lines. Each of the first x lines will have 3 numbers:
- The move of the snake . 0 if it moves forward, 1 if it turned right, -1 if it turned left
- A boolean representing if the snake 'ate' food.
- A boolean representing wether the snake is alive or not by the end of the turn
In each turn there is a extra line with two numbers, the coordinates of the newly spawned food. a -1, -1 is given if there is no new food in that turn
Last line is the game status.
The game status is a number between [0, number_of_players) representing the index of the winner. if game_status == 100, then there wasa tied, 
and if game_status == 500, then there was a game error.

## Command Flags and setup
the program recieves at least 6 flags. 
-the number of players
- the path to the initial map
- the path to wrie the final results
- the reading timeout (how much time it should wait for each player
-the maximim number of moves
and then for each player, the path to the algorithm it should play

for example `/Main 2 ./snakeGame/worlds/world_30_30_2_players.txt ./result.txt 2 30 ./snakeGame/DemoSnake.py ./snakeGame/DemoSnakeLog.py`

## Compilation
To compile I used: `g++ Main.cpp GameSpawner.cpp PipeWrapper.cpp snakeGame/WorldController.cpp snakeGame/Snake.cpp -lglog -o Main`
