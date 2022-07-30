# BoxCollider2D
`BoxCollider2D` is always a `Parent` of a `RenderedObject2D`[*](https://github.com/KudoTeam/KudoEngine/wiki/Classes#renderedobject2d).  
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
bool IsColliding(List<string>? tags = null); // Check if colliding with another BoxCollider2D with a certain tag/tags
List<BoxCollider2D> GetCollisions(List<string>? tags = null); // Get all BoxColliders2D this collider is colliding with
```

# Camera
`Camera` is an *unrendered* object.
It is used to capture the scene.
There can be any number of `Cameras`, however, there is only  
one `ActiveCamera`. (see [Basic Variables](https://github.com/KudoTeam/KudoEngine/wiki#basic-variables))

### Properties
```cs
public Vector2 Position { get; set; }
public float Rotation { get; set; }
public float Zoom { get; set; }
```

### Methods
```cs
// None
```

# Log
`Log` is a simple logging system.  

### Methods
```cs
public static void write(dynamic message); // Normal Console Log
public static void mark(dynamic message) // Highlighted Console Log
public static void warn(dynamic message) // Warning Console Log
public static void error(dynamic message) // Error Console Log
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
void Update(); // This updates physics (it doesn't work without it)
```

# RenderedObject2D
`RenderedObject2D` is an *abstract* class.
It derives `Shape2D`[*](https://github.com/KudoTeam/KudoEngine/wiki/Classes#shape2d) and `Sprite2D`[*](https://github.com/KudoTeam/KudoEngine/wiki/Classes#sprite2d).

### Properties
```cs
public Vector2 Position { get; set; } = new();
public Vector2 Scale { get; set; } = new();
public string Tag { get; set; } = "RenderedObject2D"; // A cosmetic tag for debugging

public bool IsAlive { get; private protected set; }
```

### Methods
```cs
Vector2 Center(); // Get center position of RenderedObject2D instance
void Kill(); // Remove RenderedObject2D instance from memory
```

# Shape2D
`Shape2D` is a class derived from `RenderedObject2D`[*](https://github.com/KudoTeam/KudoEngine/wiki/Classes#renderedobject2d).  
It is the most basic building block of any game made in Kudo.

### Properties
```cs
// Properties of the base class
public Color Color { get; set; }
```

### Methods
```cs
// Methods of the base class
```

# Sprite2D
`Sprite2D` is a class derived from `RenderedObject2D`[*](https://github.com/KudoTeam/KudoEngine/wiki/Classes#renderedobject2d).  
It is a more advanced building block, however, it is still very similar to `Shape2D`[*](https://github.com/KudoTeam/KudoEngine/wiki/Classes#shape2d).

### Properties
```cs
// Properties of the base class
public Bitmap Sprite { get; set; } // Texture
```
[Convert file to Bitmap]()

### Methods
```cs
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
void AddSprite(string name, Rectangle section); // Add a sprite (section of sprite sheet)
Bitmap GetSprite(string name); // Get a sprite by name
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
Vector2 Zero(); // Returns X and Y as 0
```
