# Asteroids class

Asteroids class, is the class we use to create the asteroids in the game. It's inheriting several variables and methods from the Init class, but these are describe on the Init wiki page. 

The constructor initializes the asteroids by setting the different properties:

+ Position - Sets a random starting position in the game window
+ Scale - Sets a random size of the asteroid.
+ Tileset - loads a tiles from the graphics
An image is extracted from this tileset and put in asteroidSprite. The center of rotation is set to the center of the image, in order to rotate the image correctly.

Furthermore the constructer takes two arguments - speed and rotation speed, which dictates the movement speed and the speed of rotation around it itself relatively.


In the method move, speed and the direction is added to the asteroids position. The direction is a random number between 0 - 360 initialized in the top of the Asteroids class as rndDir.

The wrapper method "wraps" the asteroid, which means when it exits the game window on the right side, it reappears on the left side of the game window. The method takes an image as an argument, which it uses when to shift the position of the asteroid, so the image is halfway out of the game window on the right side, before it appears halfway in the game window on the left side. This is also applied for top and bottom, so the asteroid never leaves the screen.

At last it has the update method, which currently just runs the move method. The thought behind the update method is, if we where to have multiple methods that would need update each frame, we could put them all in the asteroids own update method, which then can be called in the Game class. This makes sure we only need to call a single a method, and therefore simplifies the Game class code.