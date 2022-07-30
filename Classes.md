## Vector2
`Vector2` is a data type that stores an `X` and a `Y` value.  
It is used to represent any 2-dimensional data.

### Properties
```cs
```

### Methods
```cs
Vector2 Zero(); // Returns X and Y as 0
```

## Log
`Log` is a simple logging system.  

### Methods
```cs
public static void write(dynamic message); // Normal Console Log
public static void mark(dynamic message) // Highlighted Console Log
public static void warn(dynamic message) // Warning Console Log
public static void error(dynamic message) // Error Console Log
```

## SpriteSheet
`SpriteSheet` is a data type that stores a `Bitmap`.  
It contains a `Dictionary` called "Map" with names and position and scale values  
that are used to find textures in the `SpriteSheet`.

### Properties
```cs
```

### Methods
```cs
void AddSprite(string name, Rectangle section); // Add a sprite (section of sprite sheet)
Bitmap GetSprite(string name); // Get a sprite by name
```

## RenderedObject2D
`RenderedObject2D` is a 

## Shape2D
`Shape2D` is a *rendered colored textureless* object.  
It is the most basic building block of any game made in Kudo.  

### Properties
```cs
```

### Methods
```cs
Vector2 Center(); // Get center position of Shape2D instance
void Kill(); // Remove Shape2D instance from memory
```

## Sprite2D
