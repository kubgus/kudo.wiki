[← Back](https://github.com/kubgus/KudoEngine/wiki/Starting-a-Project)

**How to install the KudoEngine package:**
  
1. Right-click `Dependencies` and select "Manage NuGet Packages..." <br/><br/> ![image](https://user-images.githubusercontent.com/53797257/182155971-93ed39cf-deda-44aa-9040-f86c96c6eb4a.png) <br/><br/>
1. Press the gear icon in the top-right corner <br/><br/> ![image](https://user-images.githubusercontent.com/53797257/182156458-beabc11a-a4c0-4e08-829d-8ece1aa6dc13.png) <br/><br/>
1. Press the plus icon in the top right corner
1. Select the folder where you downloaded `KudoEngine.nupkg` (Pro Tip: Store your packages in a dedicated folder for easy access)
1. Press "Update" and save the changes (press OK) <br/><br/> ![image](https://user-images.githubusercontent.com/53797257/182157761-29fd05ed-84e5-45b1-981e-c33b072e05f7.png) <br/><br/>
1. Set your `TargetFramework` to "net7.0-windows" in your `.csproj` file
1. In the "Browse" tab, search for "KudoEngine" and install it (Make sure to select the "All" option in the Package source) <br/><br/> ![image](https://user-images.githubusercontent.com/53797257/182159302-92a5a572-5818-4c81-994a-72d0d33f0b22.png) <br/><br/>

[Back to Top](https://github.com/KudoTeam/Info/wiki/Installing-KudoEngine)

<br/><br/>

## In case you get an error
Change these values in your `.csproj` file and repeat the whole process again.
```csproj
# ↑ CODE ↑ #
<OutputType>WinExe</OutputType>
<TargetFramework>net7.0-windows</TargetFramework>
# ↓ CODE ↓ #
```
