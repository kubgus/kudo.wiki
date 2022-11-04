![Development Stopped](https://img.shields.io/badge/Development-Stopped-red) <br>
`Engine Discontinued - Wiki inaccuracies expected`

**Welcome to the KudoEngine wiki!**

# How it Works
KudoEngine works with `Objects`. These can be used as a base for other objects - its `Parents`  
and it itself can be based on other objects - its `Children`.
<br/><br/>
<img src="https://i.imgur.com/tLxLfHl.png" alt="Kudo Object Tree" width="500" />
<br/><br/>
`Parents` and `Children` are relative, so they are objects themselves.  
Only a `Parent` can read and modify its `Child`'s properties, not the other way around.
<br/><br/>
<img src="https://i.imgur.com/MliGl2a.png" alt="Kudo Data-Flow Tree" width="200" />
<br/><br/>
# Basic Variables
```cs
public Color Skybox = Color.White; // Window Background Color
public Camera ActiveCamera = new(new()); // Current Camera
public int Frame { get; private set; } = 0; // Current game window frame
public Time Time { get; private set; } = new(); // Global game timer
```
# Basic Methods
```cs
void Load(); // This runs after the game is loaded
void Draw(); // This runs before the frame is rendered
void Update(); // This runs after the frame is rendered
void KeyDown(); // This runs when a key is pressed
void KeyUp(); // This runs when a key is released
```