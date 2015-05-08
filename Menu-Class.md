# Menu Class
The menu class consists of:
- Menu() Constructor
- init() method
- render() method
- update() method
- getID() method
- keyReleased(key, c) method

## Variables
These are the variables defined in the class
- private StateBasedGame game;
- static boolean paused = false;
- private int gameId;
- public static boolean pressedESC = false;

### Menu(gameId)
The menu constructor is taking a gameId, which is defined in the Main class, telling that whenever you enter this class, the gameId changes to that class. In this case it is menu = 1

## render(container, game, g)
if paused, draw the following at center of screen:  
GAME PAUSED  
1. Continue  
ESC. Quit  

else if gameOver boolean = true, draw the following:  
1. Start Over  
ESC. Quit  

else   
GAME MENU   
1. Play Game   
ESC. Quit  

### update(gc, game, delta)
The update method is used to check for ESC being pressed, as it uses GameContainer, it can't be used in the otherwise used keyReleased method below.. when ESC has been pressed, pressedESC goes true, and gc.exit() shuts down the game. System.exit() could be used though, but is actually legacy code and therefore not recommended to be used. 

### getID()
this method returns this.gameId to get the game state from other classes, it is also required by BasicGameState (a slick2D component)

### keyReleased(key, c)
This method consists of a switch, checking for when 1 or ESC is being presssed.
if the first switch (Key_1) is true, change enter the game (gamestate)
if the second switch (Key_ESC) is true, pressedESC = true, calling the update void, and shutting down the game via its if statement.
 

