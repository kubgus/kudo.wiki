# BoxCollider2D
`BoxCollider2D` is always a `Parent` of a `RenderedObject2D`[*](https://github.com/KudoTeam/Documentation/wiki/Classes#renderedobject2d).  
It adds a collider that can detect collision with other `BoxColliders2D`.

### Properties
```cs
public RenderedObject2D Rendered { get; private set; } // Child
public string Tag { get; set; } // A tag to differentiate between colliders
public Vector2 ScaleModifier { get; set; } // Size of collider relative to subject
public Vector2 PositionModifier { get; set; } // Position of collider relative to subject
```

### Methods
```cs
BoxCollider2D(RenderedObject2D rendered, string tag = "", Vector2? scaleModifier = null, Vector2? positionModifier = null); // Initialize a new BoxCollider2D for a RenderedObject2D
bool IsColliding(BoxCollider2D collider); // Check if colliding with another instance of BoxCollider2D // +4 overloads
List<BoxCollider2D> GetCollisions(List<string>? tags = null); // Get all BoxColliders2D this collider is colliding with // +1 overload
bool StopCollision(BoxCollider2D collider); // Stop all collisions with a certain collider // +4 overloads
bool StopVerticalCollision(BoxCollider2D collider); // Stop all vertical collisions with a certain collider // +4 overloads
bool StopHorizontalCollision(BoxCollider2D collider); // Stop all horizontal collisions with a certain collider // +4 overloads
```

# Button2D
`Button2D` is a simple implementation of a button

### Properties
```
public RenderedObject2D Rendered { get; private set; }
```

### Methods
```
Button2D (RenderedObject2D baseObject); // Initialize a new Button2D
bool IsHovered(); // Check if the button is hovered by the cursor
bool IsPressed(); // IsPressed() // +1 overload
```

# Camera
`Camera` is an *unrendered* object.
It is used to capture the scene.
There can be any number of `Cameras`, however, there is only  
one `ActiveCamera`. (see [Basic Variables](https://github.com/KudoTeam/Documentation/wiki#basic-variables))

### Properties
```cs
public Vector2 Position { get; set; }
public float Rotation { get; set; }
public float Zoom { get; set; }
```

### Methods
```cs
Camera(Vector2 position, float rotation = 0f, float zoom = 1f); // Initialize a new Camera
```

# Input
`Input` is a big class with input functions and variables (not events)

### Properties
```cs
public static Vector2 MousePosition { get; internal set; } = new();
public static Vector2 ScreenMousePosition { get; internal set; } = new();
```

### Methods
```cs
static bool IsKeyDown(); // Check if any key is pressed
static bool IsKeyDown(Keys key); // Check if a certain key is pressed
static List<Keys> GetKeysDown(); // Get a List of all pressed keys
static bool IsMouseDown(); // Check if any mouse button is pressed
static bool IsMouseDown(MouseButtons button); // Check if a certain mouse button is pressed
static List<MouseButtons> GetMouseDown(); // Get a List of all pressed mouse buttons
static bool MouseOver(RenderedObject2D rendered); // Check if mouse if over a RenderedObject
```


# Log
`Log` is a simple logging system.  

### Methods
```cs
static void write(dynamic message); // Normal Console Log
static void mark(dynamic message); // Highlighted Console Log
static void warn(dynamic message); // Warning Console Log
static void error(dynamic message); // Error Console Log
```

# Physics2D
`Physics2D` is always a `Parent` of a `BoxColliders2D`.  
It adds physics to a `BoxColliders2D` and its subject.

### Properties
```cs
public BoxCollider2D Collider { get; private set; } // Child
public List<string> Tags { get; private set; } // Hitbox colliders this instance interacts with

public Vector2 Velocity = new(); // Current velocity
public Vector2 MaxVelocity = new(15f, 15f); // Terminal velocity (ignored when setting Velocity manually)
public float Gravity = 0.5f; // Vertical falling velocity increase
public float Weight = 0.5f; // Horizontal velocity decrease
```

### Methods
```cs
Physics2D(BoxCollider2D collider, List<string> tags); // Initialize new Physics2D
void Update(); // This updates physics (it doesn't work without it)
```

# RenderedObject2D
`RenderedObject2D` is an *abstract* class.
It derives `Shape2D`[*](https://github.com/KudoTeam/Documentation/wiki/Classes#shape2d) and `Sprite2D`[*](https://github.com/KudoTeam/Documentation/wiki/Classes#sprite2d).

### Properties
```cs
public Vector2 Position { get; set; } = new();
public Vector2 Scale { get; set; } = new();
public float Rotation { get; set; } = 0f;
public string Tag { get; set; } = "RenderedObject2D"; // A cosmetic tag for debugging
public int Layer { get; set; } = 0; // Rendering layer (0 is the lowest)

public bool IsAlive { get; private protected set; }
```

### Methods
```cs
Vector2 Center(); // Get center position of RenderedObject2D instance
void Kill(); // Remove RenderedObject2D instance from memory
```

# ScriptBehaviour
`ScriptBehaviour` is an abstract class that is used to create scripts for your Kudo Games. They contain virtual event methods that you can use to run scripts.

### Methods
```cs
public virtual void Draw();
public virtual void Update();
```

# Shape2D
`Shape2D` is a class derived from `RenderedObject2D`[*](https://github.com/KudoTeam/Documentation/wiki/Classes#renderedobject2d).  
It is the most basic building block of any game made in Kudo.

### Properties
```cs
public Color Color { get; set; }
// Properties of the base class
```

### Methods
```cs
Shape2D(Vector2 position, Vector2 scale, Color color, float rotation = 0f, string tag = "Shape2D", int layer = 0); // Initialize a new Shape2D
// Methods of the base class
```

# Sprite2D
`Sprite2D` is a class derived from `RenderedObject2D`[*](https://github.com/KudoTeam/Documentation/wiki/Classes#renderedobject2d).  
It is a more advanced building block, however, it is still very similar to `Shape2D`[*](https://github.com/KudoTeam/Documentation/wiki/Classes#shape2d).

### Properties
```cs
public Bitmap Sprite { get; set; } // Texture
// Properties of the base class
```
[Convert file to Bitmap]()

### Methods
```cs
Sprite2D(Vector2 position, Vector2 scale, Bitmap sprite, float rotation = 0f, string tag = "Sprite2D", int layer = 0); // Initialize a new Sprite2D
// Methods of the base class
```

# SpriteSheet
`SpriteSheet` is a data type that stores a `Bitmap`.  
It contains a `Dictionary` called "Map" with names and position and scale values  
used to find textures in the `SpriteSheet`.

### Properties
```cs
public Bitmap Sprite { get; private set; } // Texture
public Dictionary<string, Rectangle> Map { get; private set; } = new();
```
[Convert file to Bitmap]()

### Methods
```cs
SpriteSheet(Bitmap sprite); // Initialize a new SpriteSheet
void AddSprite(string name, Rectangle section); // Add a sprite (section of sprite sheet)
Bitmap GetSprite(string name); // Get a sprite by name
```

# Text2D
`Text2D` is an object for displaying text on the screen.

### Properties
```cs
public string Text { get; set; }
public Color Color { get; set; }
public Font Font { get; set; }
// Properties of the base class
```

### Methods
```cs
Text2D(Vector2 position, Vector2 scale, string text, Color color, float rotation = 0f, Font? font = null, string tag = "Text2D", int layer = 0); // Initialize a new Text2D
// Methods of the base class
```

# Vector2
`Vector2` is a data type that stores an `X` and a `Y` value.  
It is used to represent any 2-dimensional data.

### Properties
```cs
public float X { get; set; }
public float Y { get; set; }
```

### Methods
```cs
Vector2(float x, float y); // Initialize a new Vector2 // +2 overloads
Vector2 Zero(); // Returns X and Y as 0
Vector2 Copy(); // Initialize a new Vector2 based on this Vector2
Vector2 Add(Vector2 vector); // Return a Vector2 value added to this Vector2
Vector2 Subtract(Vector2 vector); // Return a Vector2 value subtracted from this Vector2
Vector2 Multiply(Vector2 vector); // Return a Vector2 value multiplied by this Vector2
Vector2 Divide(Vector2 vector); // Return this Vector2 divided by a Vector2 value
Vector2 Abs(); // Return a Vector2 with absolute values based on this Vector2
Vector2 Pow(double power); // Return this Vector2 raised to the specified power
Vector2 MoveTowards(Vector2 target, float step = 1f); // Calculate a position to move towards another Vector2
Vector2 MoveInDirection(double angle, float step = 1f); // Calculate a position to move in direction of a specified angle
float GetRelativeAngle(Vector2 vector); // Calculate the angle of another Vector2 relative to this object
double HowFarIs(Vector2 vector); // Returns the length between this Vector2 and another Vector2
```
