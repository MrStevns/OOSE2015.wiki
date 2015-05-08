# Init Class

The init class is the super class of both the Player and the Asteroid class. 

The init class creates a bunch of variables (all commented in the code), and initializes a few as well.

It consists of 5 methods.

getCollisionBox  
This method returns a Rectangle that is used to calculate collision. The method has 5 arguments, image, offsetX, offsetY, offsetWidth and offsetHeight.

The image is used to determine the length and height of the collision box. The offsets is used to manually change the collision box's four sides. 

update  
This method takes an image as argument, and simply rotate the image using the _rotationSpeed that is both applied in the Player and Asteroid classes.

render  
This method takes an image as the only argument. It draws the image on the current position and scales the image.
This method is used in both Player and Asteroid class, and is used to draw both on the screen on their relative position.

getPosition  
This method is a getter used only to get the current position of either an Asteroid or the Player.

getRotationSpeed  
This method is a getter used only to get the current rotationSpeed of either an Asteroid or the Player.