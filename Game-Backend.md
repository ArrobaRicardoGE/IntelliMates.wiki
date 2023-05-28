# Game backend

## Overview

Game backend allows for the selection of a game, the creation of multiple child processes that 'play' the game, and the communication between the game and those process.

## Process creation
Process creation must be done using **GameSpawner**, that has the interface for launching a game with x players, and making 2*x pipes for communication between players and the main proces. Each of the child process will continue to write output normally to stdin and to stdout.

## Process comunication
Comunication is only avalaiable from child process to the master process and viceversa.It occurs turn by turns.
Process communication should happen through the class **PipeWrapper** that provides an interface for writing and reading with timeouts

### Child process reads
Reads occur normally in child processes using stdin
### Child process writes
Writes must be flushed (in python use flush=True). After flushing all data will be read as a single input.
Flushing data twice without waiting for master input will result in undefined behaviour (such as no data being read in the next turn);

Communication occurs in turns, meaning that one should read after every write (the opposite doesn't apply), to guarantee good behaviour.

### Main process writes.
To write, first add data to the buffer via `PipeWrapper.add()`, then use `PipeWrapper.write_data()`, which will add a EOL to your data
and write it in the pipe

### Main process reads.
Reading will read the entire buffer, which can then be used using the string or a stringstream. Reads will wait until there is data in the buffer and then read it all, unless it timesout, in which case it returns an empty string.

# Linking Libraries
Game Backend use c++ gtest and glog, you have to install them before using this. When compiling link the files with `-lglog -lgtest`


