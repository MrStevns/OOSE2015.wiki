# Structure of the player class

## Variables
+ private boolean keyPressed
+ private boolean leftPressed
+ public int playerLife
+ protected Input input
+ public Sound explosion
+ public Sound shieldRemoval
+ public Sound shieldEnable

The variables that are public are used in other classes, private variables are only to be used in the Player class. 

We initialize the variables, because when the game resets, the variables should as well.
- position = new Vector2f();
- displacement = new Vector2f();
- scale = 0.8f; //The image is 0.x smaller or 1.x larger than origin.
- tileset = new Image("SpaceshipSheet.png"); // The spritesheet
- playerSprite = tileset.getSubImage(0, 0, 64, 64); // the player sprite, taken from a part of the spritesheet
- playerLife = 3; //How much life should the player start with?
- explosion = new Sound("master explosion.ogg");
- shieldRemoval = new Sound("ShieldDisable.ogg");
- shieldEnable = new Sound("ShieldEnable.ogg");

playerSprite.setCenterOfRotation(playerSprite.getWidth() * scale / 2, playerSprite.getHeight() * scale / 2); //Set the origin of the player sprite in center.

position.x = 300; // Player spawn position on x

position.y = 200; // Player spawn position on y

## Methods
### getRotation()
the getRotation method returns the playerSprite.getRotation() and is used by the Projectile class for getting the position. 

### update()
The update does only one thing, keeps the inputControl method updated. This ensures that anything that should be checked all the time. Through the inputControl, it also updates information form playerMovement

### playerMovement()
When the method has been called, several things will happen:
the wrapper method is being called, and afterwards the game will check whether keyPressed is equal to true, if that happens.. it run through and allow the player to move forward, and update its position, rotation etc... 
if keyPressed is not true, it will slowdown the player and at last stop.

If leftPressed is true, the player rotate to the left, else if NOT leftPressed, the player will rotate right.
if no key is pressed, the player will not move.

### wrapper()
The wrapper methods takes an image, in this case.. a sprite. It checks for whenever the player position leaves the edge of the window on the x and y axis, no matter where.. it will wrap around itself and return on the opposite side of the window.

### inputControls()
inputControls runs through the playerMovement method every time it is called, afterward it checks for a key UP being held down, if that it that... it sets keyPressed = true
the next if checks for the key not being held down, and sets the keyPressed false.
else if LEFT is being held down, set leftPressed = true, else false.. meaning you either are able to press left or right.
If nothing is pressed, the rotationSpeed is set to zero, meaning the player will not rotate.

