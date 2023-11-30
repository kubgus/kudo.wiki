## Update 2023:
Add the following line to your `csproj` file:
```csproj
<UseWindowsForms>true</UseWindowsForms>
```

<br>

<p align="right">Kudo now uses .NET 7.0</p>

**How to Start a Project with KudoEngine:**

1. Create a new `Console App` project in your solution 
2. Download the latest release of the [KudoEngine Library](https://github.com/KudoTeam/KudoEngine/releases) (you need access)
3. [Install KudoEngine](https://github.com/kubgus/KudoEngine/wiki/Installing-KudoEngine) 
4. Return to your project
5. `Program.cs`
```cs
using KudoEngine;

namespace KudoGame
{
    class Program
    {
        static void Main()
        {
            YourGame _ = new();
        }
    }
}
```
6. Create `YourGame.cs` (name it however you want)
```cs
using KudoEngine;

namespace KudoGame
{
    internal class YourGame : Kudo
    {
        public YourGame() : base(new Vector2(512, 512), "Your Title Here!") { }

        // CODE START //

        public override void Load()
        {
            
        }

        public override void Update()
        {
            
        }
    }
}
```
7. Customise your game
```cs
                         /*  ↓ Window Size ↓  */  /*  ↓ Window Title ↓  */
public YourGame() : base(new Vector2(1000, 625), "A very cool game title!") { /* Nothing goes here! */ }
/* ↓ Write Code Below ↓ */
```