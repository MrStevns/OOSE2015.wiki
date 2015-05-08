# The gameover class
This class is called whenever the player dies. It does nothing else than simply tell that the player died, show the score you ended up with, and tell to press ESC.

### render()
render class draws text to the screen when the class has been called

### public void keyReleased(int key, char c)
This method consists of a switch, checking for what should happen when ESC has been released. Afterwards the the class is calling game.enterState to tell that it should load the menu class.


