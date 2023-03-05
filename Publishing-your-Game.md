**How to publish a release version of a game in KudoEngine:**

<br>

1. Open a Developer Powershell by right-clicking your project and selecting "Open in Terminal". <br><br>
![image](https://user-images.githubusercontent.com/53797257/222938105-5e0f26ec-f510-4c9f-b1d8-b3970215ac63.png)

<br>

2. Paste this line into the Powershell and press enter. This may take a while.
```
dotnet publish -r win-x64 -c Release /p:PublishSingleFile=true /p:PublishTrimmed=true
```

<br>

3. Navigate to `YourProject\bin\Release\net7.0-windows\win-x64\publish\` and find your .exe file. Now you can share it anywhere on Windows and it will work.
