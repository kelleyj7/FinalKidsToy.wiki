The game code can be found [here](https://github.com/kelleyj7/FinalKidsToy/blob/main/MagnetGame.ino)

When writing the game code I wanted to make sure I kept a high score every round as well as a lookout for possible issues with the system.  The main issue I saw was that if the user were to pull up on the magnet it would display a negative score so I made sure the minimum value was 0.  I could have made this an unsigned integer however you would then increase your score by pulling.  

I also made sure to look for the load cell calibrations every game.  the cell, especially in its current setup, may not be 100 percent accurate so before I start each game I take the current value and add or subtract it to every value of the game as if would even out the error.  

Here is the code in action:
[YouTube Short of the Game](https://www.youtube.com/shorts/z-MUI6EbcN0)

I have made a few minor changes including changing the Lbs to points as I had to change the sensitivity of the load cell to be more responsive to small objects.  So the value given is no longer pounds but rather points for the game.  

I also added a system to detect human pressure being put on the magnet. If the points go up by more than 100 in one second that means that it is not a real input as the weight was made by the user pressing down or the objects would have fallen down.
