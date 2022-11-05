Things that don't have their own category.

# Additional Methods
```cs
static Bitmap BitmapFromFile(string filename); // Creates a Bitmap from a .png file in the `Assets` folder
static float DegreesFromRadians(float value); // Convert a radian value to degrees
static float RadiansFromDegrees(float value); // Convert angle in degrees to a radian value
```

# The ExpandableObject
*experimental*
```cs
ExpandableObject enemy = new ExpandoObject();
enemy.Set("sprite", new Sprite2D(new(), new(20,20), BitmapFromFile("Sprites/Zombie")));
enemy.Set("collider", new BoxCollider2D(enemy, "enemy"));

enemy.Get("sprite").Position;
enemy.Get("collider").Tag;
```