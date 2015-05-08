# Game Class

This class initializes, updates and renders everthing when the game is in the game state, and is running. The "playable state" of the game.

In the constructor it takes a single argument called gameId, this is defined in the Menu class, and is used to control the current state of the game. (Menu, running or game over).

The enter method is used to restart the game when the game is over. It restarts and inits everything over again.

The init method is creating all the asteroids, the player, the projectile and sets the player score to 0. 
Furthermore it's calling init and input classes in the Player object and the projectile object.

The update method, is were it calls all the different classes update methods, and basically runs the game.
This is also were all the collision checking is happening. One for loop loops through all the projectiles and check for collision with an asteroid.
Another for loop runs through all of the asteroids and checks for collision with the player. If there is a collision it creates a new astroid in the corresponding point in the array of asteroids This overrides the asteroid it collided with, and therefore removes it.

The render method is responsible for drawing all the graphics to the screen. This is done by calling the render methods of each class that needs to be rendered.  
This class also draws the hud, which includes player HP, player Score and the protection cooldown.  
If debugging is enabled it also draws the collision boxes around the asteroids and the player.

playerIsDmg is controlling player life and protection cooldown. When player is hit, this methods is called and subtract one life from the player, and makes him invincible for the protection cooldown period, by setting playerIsHit to false.  

getId is a getter used by other classes to get the current game state.

keyReleased is used to check if the player is pressing esc, which will change the game state and pause the game.  
It is also checking if the tab key is pressed. This will enable debug mode by calling the toggleDebugger method.

toggleDebugger is simply setting debugging to true if it's false, and to false if it's true.

getPoint is a getter used to get the current player score.