Welcome to the ECE287-Project wiki! Ren Yung Huang and Justin Ward


High Level Description of the problem:
This project required knowledge of driving and using a VGA display, logic and implementation in Verilog, and design of the entities. Prior, however, the game logic would have to be designed. An FPGA DE2-115 board would have to be used to control a user "ship" that is able to move from left to right and fire projectile missiles at the enemy every 3 seconds. The enemy "ships" are designed to operate uniformly as the move one space at a time from start position to the left every second until the leftmost enemy reaches the leftmost boundary then start moving the the right. The enemy line moves to the right at the same pace until the rightmost enemy reaches the rightmost boundary and then the entire set of enemies moves in space down and the movement process repeats. The enemy ship also shoots projectile missiles at the user when the user ship is shares the same x-position as the enemy. if either the enemy or user is hot with a missile their ship entity disappears to black and they die. If the user dies he is regenerated and the game resets up to 3 times as he has 3 lives. If the enemy line reaches the user's y-position the game is over. If the user gets hit 3 times the game is over. In each of these cases the user loses. If the user destroys all enemies the game is over and the user wins. Then all of this would be displayed to the monitor using the VGA display. The display includes a start screen, the entire process of the game logic, the lives remaining, and the game over screen. A reset buttons starts the game over from the start screen. 

Description of design: 

640*480 frame
Player:
1. player set to a 15*15 square
2. player location set to P(320, 0)
3. When player touch left side stay in the same position - In our case is P(0, 0)
4. When Player touch right side stay in the same position - In our case is P(640 - 15(player width), 0)
5. When KEY[3] was press player position - 1 -> P(x-1, y). // Need to debounce the button
6. When KEY[1] was press player position + 1 -> P(x+1, y). // Need to debounce the button
7. When KEY[0] was press player shoot

Enemy:
1. enemy set to a 15*15 square
2. enemy location set to P(320, 240)
3. every sec enemy goes left -> enemy position x-1 -> when x == 0 enemy goes right every sec
4. when x >= 625 enemy goes down and goes left 1 -> enemy position p(x-1, y-1)
5. when enemy y == 0 -> game over

State:

1. START:
Waiting for user to press the start button(KEY[2]) to start the game

2. START_GAME:
Checking if the user hit all enemy or user die, if the user hit all enemy state goes to PLAYER_WIN, if user die state goes to ENEMY_WIN. 

3. PLAYER_WIN:
Goes to win state

4. ENEMY_WIN:
Goes to GAME_OVER state

5. WIN:
Draw a YOU WIN screen -> if start button(KEY[2]) was press -> goes to START state

6. GAME_OVER:
Draw a GAME OVER screen -> if start button(KEY[2]) was press -> goes to START state

Conclusion: 
1. The space_invader.v code should be improved: 
> enemy shoud have to wait some second to move to another position

> button should be debounce

2. vga_driver_memory_double_buf

> on line 292 we tried to pass in the x position for player and tried to see if the value was pass correctly in line 479, the value change quickly -> might be some debounce problem

> need to change line 477 from manual write to auto write to match the space_invader.v frame


Citations from which design elements are borrowed from in and out of class:

module vga_driver_memory_double_buf is provided from Dr. Peter Jamieson