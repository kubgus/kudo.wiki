Welcome to the KudoEngine wiki!

# Documentation
Everything you need to know to make games with KudoEngine!

## Object Separation
Objects in KudoEngine are divided into three categories:
* `Objects`
* `Extenders`
* `Miscellaneous`

These object types represent a hierarchy of items.
  
<img src="https://i.imgur.com/MZdTDyj.png" alt="Object Hierarchy Tree" width="750" />
<br/><br/>

`Miscellaneous` objects enable functions within the game. They do not directly affect things that happen on screen.  
`Objects` on the other hand directly affect what happens on screen. `Extenders` expand the behavior of `Objects` and other `Extenders`.  
<br/>

`Miscellaneous` **Examples:**
* Vector
* Log

`Object` **Examples:**
* Shape2D
* Sprite2D
* Camera

`Extender` **Examples:**
* BoxCollider2D
* Physics2D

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
`Shape2D` takes **3 compulsory** and **1 optional** argument:
```cs
Vector2 position, // Compulsory
Vector2 scale, // Compulsory
Color color, // Compulsory
string tag = "Shape2D" // Optional
```

#### Methods
`Shape2D` has **1 public method**:
```cs
Kill() // Remove Shape2D instance from memory
```

### Sprite2D
`Sprite2D` is a *rendered colorless textured* `Object`.  
It is a more advanced building block, however, it is still very similar to `Shape2D`.  
Textures must be stored in a `.png` file in the `Assets` folder

It has **5 public variables** and **1 { get; private set; }** variable:
```cs
public Vector2 Position; // X & Y position of the top-left corner
public Vector2 Scale; // Size of the sprite
public string Directory; // A .png file for the texture (name only)
public string Tag; // A cosmetic tag for debugging
public Bitmap Sprite; // A converted .png image for rendering

public bool isAlive { get; private set; } // Check if shape exists
```

#### Initialization
`Sprite2D` takes **3 compulsory** and **1 optional** argument:
```cs
Vector2 position, // Compulsory
Vector2 scale, // Compulsory
string directory, // Compulsory
string tag = "Sprite2D" // Optional
```

#### Methods
`Sprite2D` has **1 public method**:
```cs
Kill() // Remove Sprite2D instance from memory
```

### Camera
`Camera` is an *unrendered* `Object`.
It is used to capture the scene.

It has **3 public variables**:
```cs
public Vector2 Position = new(); // X & Y position of the top-left corner
public float Rotation; // Rotation around its top-left corner (360 degrees)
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