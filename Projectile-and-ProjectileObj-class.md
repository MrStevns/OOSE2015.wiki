The Projectile class is for creating projectiles

The Projectile class is a linked list. The list consist of Projectile objects made from ProjectileObj class.

Projectile class has class pointers to the first and the last element in the linked list, first element was made public so that game class could get direct access.
+ public ProjectileObj firstObj;
+ private ProjectileObj lastObj;

The Projectile objects themselves has access to the next and previous element in the list, 
(from ProjectileObj class)
+ private ProjectileObj nextObj;
+ private ProjectileObj prevObj;

The Projectile Objects have a timer, so that it can be determined when they should die!,
public int timer;

They have position, the placement on the screen, and displacement, the movement on the screen calculated from speed. They also have rotation, their rotation on the screen. 
+ protected Vector2f position, displacement;
+ protected float scale;
+ protected float rotation;
+ protected float speed;

They have an image, 
+ public Image projectileSprite;

All these variables are initiated in two constructors. One constructor if the projectile object is the first in the list, other constructor when the projectile is not the first in the list. 

They have collision detection, 
+ Rectangle getCollisionBox(Image sprite, int offsetX, int offsetY, int offsetWidth, int offsetHeight) {
+ return new Rectangle((int)position.x+offsetX, (int)position.y+offsetY, sprite.getWidth()+offsetWidth, sprite.getHeight()+offsetHeight);
+ }

The Projectile objects are depending on the location of the player when they are created,
+ public void setPos(Vector2f playerPos) { 

And depending on the player rotation, 
+ public void setRotation(float playerRotation) {
+ rotation = playerRotation;//
+ }

Projectile Objects have an update method, to calculate their movement and increase their timer(towards their death!)

Projectile Objects have a wrapper, to figure out when they cross the screen and appear on the other side of the screen. 

Projectile Objects also have a render method to draw them on the screen, using their image(sprite)
	
The Projectile class has an input object so that it can take keyboard input (space bar for shooting)
public Input input;

The Projectile class has max projectile variable, so that the player can only shoot a limited amount of projectiles at the same time. 
+ private int maxProjectile;

The Projectile class has a projectileCount variable, in this is stored the number of projectiles alive. 
+ private int projectileCount;

The Projectile class has variables as part of a timer, so that the projectile is jammed for a short while after shooting. This is a little bit buggy implementation, the counter is not synchronized to reset exactly when the player is shooting.  
+ private long msCount;
+ private int msDist;
+ private long lastMs;
+ private boolean isJammed;

The Projectile Class has private methods, so that the public update method makes method calls to these private methods. 
+ public int update(Vector2f playerPos, float playerRotation) throws SlickException {
+ .....
+ createProjectiles(playerPos, playerRotation);
+ moveProjectiles();
+ .....
+ }

The createProjectiles method creates new projectiles, it takes the player position and the player rotation as arguments. After a projectile is created it becomes a chain in the link list and is being moved when moveProjectiles method is called(looping through the list and updating all objects in the list), or killed if its timer goes above 300. Arguably writing 300 directly in the code is bad programming, it should have been replaced with a class variable.  

The createProjectiles method checks that space is being pressed and that it is not jammed(after doing one shot) and that the number of projectiles is less than the maximum number allowed,
+ private void createProjectiles(Vector2f playerPos, float playerRotation) throws SlickException {
+ ....
+ if (input.isKeyPressed(Input.KEY_SPACE) && projectileCount <= maxProjectile && !isJammed) {
+ .....

The method then sets the isJammed boolean to true, and creates projectiles. It is making every newly created projectile first in the list and at the same time making this newly created projectile point to the old projectile, and the old projectile point backwards to the new projectile. 
+ if (firstObj != null) {
+ firstObj = new ProjectileObj(firstObj);// new projectile														
+ firstObj.getNext().setPrev(firstObj); 
+ ....

And finally the newly created projectile is being set at the player rotation and position. Arguably these methods could have been replaced with arguments in the two constructors. 
+ firstObj.setRotation(playerRotation);
+ firstObj.setPos(playerPos);

The Projectile class has a render method, this method loops through the linked list and calls render method on all objects in the list. 

The Projectile class has a method that returns the linked list as an array. In this way game class can do direct manipulation of the objects in the linked list. This structure was made in order to implement collision detection, as well as kill the objects directly from game. 
+ public ProjectileObj[] getProjectileObjList(){
+ ....