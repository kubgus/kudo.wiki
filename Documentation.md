Welcome to the KudoEngine wiki!

# Documentation
Everything you need to know to make games with KudoEngine!

## Object Separation
Objects in KudoEngine are divided into two categories:
* `Objects`
* `Extenders`

These object types represent a hierarchy of items.
  
<img src="https://i.imgur.com/MZdTDyj.png" alt="Object Hierarchy Tree" width="750" />
<br/><br/>

`Objects` on the other hand directly affect what happens on screen. `Extenders` expand the behavior of `Objects` and other `Extenders`.  
<br/>
***


`Object` **Examples:**
* Shape2D
* Sprite2D
* Camera

`Extender` **Examples:**
* BoxCollider2D
* Physics2D

## Basic Variables
```cs
public Color Skybox = Color.White; // Window Background Color
public Camera ActiveCamera = new(new(),1); // Current Camera
```

## Basic Methods
```cs
void Load(); // This runs after the game is loaded
void Draw(); // This runs before the frame is rendered
void Update(); // This runs after the frame is rendered
void KeyDown(); // This runs when a key is pressed
void KeyUp(); // This runs when a key is released
```

## Types

### Vector2
`Vector2` is a data type that stores an `X` and a `Y` value.  
It is used to represent any 2-dimensional data.

#### Methods
`Vector2` has **1 public method**:
```cs
Vector2 Zero(); // Returns X and Y as 0
```

### SpriteSheet
`SpriteSheet` is a data type that stores a `Bitmap`.  
It contains a `Dictionary` called "Map" with names and position and scale values  
that are used to find textures in the `SpriteSheet`.

#### Methods
`SpriteSheet` has **2 public methods**:
```cs
void AddSprite(string name, Rectangle section); // Add a sprite (section of sprite sheet)
Bitmap GetSprite(string name); // Get a sprite by name
```

## Objects

### Shape2D
`Shape2D` is a *rendered colored textureless* `Object`.  
It is the most basic building block of any game made in Kudo.  

It has **4 public variables** and **1 { get; private set; }** variable:
```cs
public Vector2 Position; // X & Y position of the top-left corner
public Vector2 Scale; // Size of the shape
public Color Color; // Color of the shape
public string Tag; // A cosmetic tag for debugging

public bool isAlive { get; private set; } // Check if shape exists
```

#### Initialization
`Shape2D` takes either **3 compulsory** and **1 optional** argument:
```cs
Vector2 position, // Compulsory
Vector2 scale, // Compulsory
Color color, // Compulsory
string tag = "Shape2D" // Optional
```

#### Methods
`Shape2D` has **2 public methods**:
```cs
Vector2 Center(); // Get center position of Shape2D instance
void Kill(); // Remove Shape2D instance from memory
```

### Sprite2D
`Sprite2D` is a *rendered colorless textured* `Object`.  
It is a more advanced building block, however, it is still very similar to `Shape2D`.  
Textures must be stored in a `.png` file in the `Assets` folder

It has **4 public variables** and **2 { get; private set; } variables**:
```cs
public Vector2 Position; // X & Y position of the top-left corner
public Vector2 Scale; // Size of the sprite
public string Tag; // A cosmetic tag for debugging
public Bitmap Sprite; // A converted .png image for rendering

public string Directory { get; private set; } // A .png file for the texture (name only)
public bool isAlive { get; private set; } // Check if shape exists
```

#### Initialization
`Sprite2D` takes either **3 compulsory** and **1 optional** argument:
```cs
Vector2 position, // Compulsory
Vector2 scale, // Compulsory
string directory, // Compulsory
string tag = "Sprite2D" // Optional
```
or **3 compulsory** and **1 optional** argument:
```cs
Vector2 position, // Compulsory
Vector2 scale, // Compulsory
Bitmap sprite, // Compulsory
string tag = "Sprite2D" // Optional
```

#### Methods
`Sprite2D` has **2 public methods**:
```cs
Vector2 Center(); // Get center position of Sprite2D instance
void Kill(); // Remove Sprite2D instance from memory
```

### Camera
`Camera` is an *unrendered* `Object`.
It is used to capture the scene.
There can be any number of `Cameras`, however, there is only  
one `ActiveCamera`. (see Basic Variables)

It has **3 public variables**:
```cs
public Vector2 Position = new(); // X & Y position of the center
public float Rotation; // Rotation around the center (360 degrees)
public float Zoom; // Scene scale
```

#### Initialization
`Sprite2D` takes **1 compulsory** and **2 optional** argument:
```cs
Vector2 position, // Compulsory
float rotation = 0f, // Optional
float zoom = 1f // Optional
```

#### Methods
`Sprite2D` has **0 public methods**:

## Extenders

### BoxCollider2D
`BoxCollider2D` extends `Shape2D` and `Sprite2D`.  
It adds a collider that can detect collision with other `BoxColliders2D`.

It has **4 public variables**:
```cs
public dynamic Subject; // Extended object
public string Tag; // A tag to differentiate between colliders
public Vector2 ScaleModifier = new(); // Size of collider relative to subject
public Vector2 PositionModifier = new(); // Position of collider relative to subject
```

#### Initialization
`BoxCollider2D` takes either **1 compulsory** and **3 optional** arguments:
```cs
Shape2D shape, // Compulsory
string tag = "", // Optional
Vector2 scaleModifier = new(), // Optional
Vector2 positionModifier = new() // Optional
```
or **1 compulsory** and **3 optional** arguments:
```cs
Sprite2D sprite, // Compulsory
string tag = "", // Optional
Vector2 scaleModifier = new(), // Optional
Vector2 positionModifier = new() // Optional
```

#### Methods
`BoxCollider2D` has **2 public methods**:
```cs
bool IsColliding(List<string>? tags = null); // Check if colliding with another BoxCollider2D with a certain tag/tags
List<BoxCollider2D> GetCollisions(List<string>? tags = null); // Get all BoxColliders2D this collider is colliding with
```

### Physics2D
`Physics2D` extends `BoxCollider2D`.  
It adds physics to a `BoxColliders2D` and its subject.

It has **4 public variables** and **2 { get; private set; } variables**:
```cs
public BoxCollider2D Collider { get; private set; } // Affected Collider
public List<string> Tags { get; private set; } // Collider tags this instance interacts with
public Vector2 Velocity = new(); // Current velocity
public Vector2 MaxVelocity = new(15f, 15f); // Terminal velocity (ignored when setting Velocity manually)
public float Gravity = 0.5f; // Vertical falling velocity increase
public float Weight = 0.5f; // Horizontal velocity decrease
```

#### Initialization
`BoxCollider2D` takes **2 compulsory arguments**:
```cs
BoxCollider2D collider, // Compulsory
List<string> tags // Compulsory
```

#### Methods
`BoxCollider2D` has **1 public method**:
```cs
void Update(); // This updates physics (they don't work without it)
```