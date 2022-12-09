**YouTube Link: https://youtu.be/lnxS8m8-qH8**

For our ECE287 final project, we worked to implement the popular arcade game, "Pong", in the Verilog programming language using VGA components. The project works by emulating the natural features of Pong, and can use player input to move paddles and deflect the ball in the opposite direction. This repository and the files inside are designed to emulate and display the game's key features using the Cyclone IV-E DE2-115 FPGA board.

The game of PONG was originally released in 1972 for the ATARI game system by engineers Allan Alcorn and Nolan Bushnell. Being as one of the first video games ever developed, it uses a more simplistic design to simulate table tennis onto a virtual screen. The main goal of the game is to use paddles, each representing a player for two players each, to send a ball towards your opponent to score points upon getting a goal. The ball can be reflected off paddles, and would bounce off the walls of the field to provide inconsistency in ball movement and player strategy.

This design was implemented in Verilog by creating the displayed objects, being the paddles and ball, to initially set up the game. After creating the field, the game works with clock cycles to continuously move the ball and move a paddle whenever an input is received. The ball movement path is designed by initially moving diagonally by incrementing the X-coordinate and Y-coordinate of the ball by 1 pixel per clock cycle. A collision detection system is called whenever the ball reaches an outer bound or comes into contact with one of the paddles. This is called by checking the x-coordinate and y-coordinate of the ball, and whenever any coordinates conflict or are the same, it changes the ball's movement equation based on the direction and position of the ball. Finally, a paddle movement system is used by taking a player input on the clock input keys, changing the Y-coordinates of the paddle, and drawing a new paddle on the new position. For two players there are two sets of keys for four keys in total, with the left two keys being Player 1, and the right two being Player 2. For all of these cases, the original ball and paddle are erased so that bounds are not conflicted and duplicate pixels are not left on the screen. And whenever the ball reaches the goal bounds, instead of resetting the game, the ball will reflect off the goal and continue through the game without resetting.

The VGA module used for this project, vga_adapter, was generously donated to us by Chris Lallo, a peer within our program, which can display a VGA output on the board based on coordinates and values that are called in. For example, the module will always be instantiated with coordinates and colors, so whenever the game draws or erases the paddles or ball, the program will constantly update to accurately reflect the changes on the screen.

In summary, this project is runnable and can be used with the DE2-115 FPGA board for VGA output. However, there are glitches within the game's code that have not been fixed. For example, whenever Player 2 moves their paddle, it will lock Player 1's functionality of their paddle, and whenever the ball reaches a corner, it will not change the direction of the ball. Regardless, this game is playable, and can provide much of the same functionality as its arcade counterpart.

**Modules used in project:**

veripong.v - Instantites the border and vga_adapter modules to provide in-game functionality and display of game mechanics and visuals.

border.v - Provides the game mechanics and visuals, including drawing and erasing objects based on clock cycles and inputs.

vga_adapter.v (Provided by Chris Lallo) - Translates gameplay onto a screen using VGA components.

**Images:**

![Picture1](https://user-images.githubusercontent.com/119461847/206813084-94d98186-e726-4477-b038-5669b24cdfa2.jpg)
![Picture2](https://user-images.githubusercontent.com/119461847/206813083-6d585e0e-e0d5-429d-a5e3-036ea864eebe.jpg)
![Picture3](https://user-images.githubusercontent.com/119461847/206813079-124bcec6-4730-4252-8e31-977d6fdfba25.jpg)