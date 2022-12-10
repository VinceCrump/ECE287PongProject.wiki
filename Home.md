![Pong](https://user-images.githubusercontent.com/119617364/206597387-bf7facdf-3f5d-43d2-b02a-44e66d9b1dfb.jpg)






# Intro
Pong - By Tommy Trinh and Vince Crump

This project takes the simple game of Pong and is simulated through Verilog. This project implements Verilog as its code and uses the key buttons on the ALTERA DE2-115 FPGA board to move up and down for both players. To operate the controls, Player 1 must use Key 0 to move down and Key 1 to move up. Player 2 must use Key 2 to move up and Key 3 to move down. In order to win this game, one player must reach 4 points in order to win. The scores of each player are displayed on the FPGA and once a player wins, the screen turns red. In order to repeat this program, one must flip the reset switch and continue on with the new game.

# Problem Description
For this project, we were assigned to create any program or game for our project. We decided to settle on one of the first computer games ever created called Pong. Pong involves two players bouncing a ball back and forth until someone misses the ball and their opponent scores. The way this program runs is automatically so if a person scores, a new ball is dropped immediately and the game continues with no pause. Paddles, ball, background are all created with a finite-state machine. As soon as a paddle or a ball moves, the previous state in which it was in is removed and the new state or location is created in a constant loop. As the x or y location of the ball constantly changes, the previous state is removed to avoid copies. To run everything smootly, there must only be one location of a certain paddle or ball at a certain time.



## pongFinal
This file is our top module which consists of our program. At the start of the program, it initializes the characteristics of the game including background color, ball x and ball y, the borders, and etc. It includes a finite state machine and to call clock to display the frames. The main functions included in our final state machine is the creation of the background color, paddle counters, scores and placements of paddles. Finally, to display to the screen, it uses clk to output frames as part of the VGA.




# Conclusion
Including time spent inside and outside of the lab, our project took around 40 hours to complete. Inside the lab we would compile and test our code to see if it would output the correct results. Two of the most difficult problems about this project included the setup of clock to run with our program and the implementation of VGA to display our project. At first, the program compiled fine but when it came to displaying Pong, there were no results so we discovered there was an issue with our VGA implementation. The main issue was that it was not ticking correctly to show up and the VGA was difficult to implement for the boundaries in which our program created. After solving this, our program finally displayed and resulted in a working Pong program. If any issues occur in this program, the reset switch will fix it. In summary, this project recreates the well known game Pong and maps controls to the ALTERA DE2-115 key buttons. The controls are implemented as: 
* Key 0 = Player 1's down key
* Key 1 = Player 1's up key
* Key 2 = Player 2's up key
* Key 3 = Player 2's down key.

In order to win, one player must score four points against their opponent and when accomplished, the screen turns red resulting in victory.







# Video
YouTube Video: https://www.youtube.com/shorts/zBDawZJIaZo

# Citations and Sources
Home picture of pong: https://www.imaginarycloud.com/blog/pong-design-perfection/

Assistance from Deniz Misirlioglu and Jose Salinas in creating a vga adapter

Draw paddles, update paddles, delete paddles - https://github.com/regishsu/fpga/blob/main/source/top_pong.sv
 
* code is modified


