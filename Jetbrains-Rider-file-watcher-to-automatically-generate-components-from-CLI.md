### How to run the generator from command line:

I like to have the code generator run automatically most of the time:

From the Genesis.CLI/ folder, assuming it's next to the Unity project folder
```
dotnet .\Genesis.CLI.dll generate --project-path="..\MyProject" --config-file .\unity_temp_config.json --solution-path="..\MyProject\MyProject.sln"
```

### File watcher config for Rider to automatically generate components when files are changed

I create a scope first

![image](https://user-images.githubusercontent.com/759989/178983836-9648665d-3468-4f03-844c-b069be5a554a.png)

```
Entitas Redux Components
file:Assets/MyProject/Sources//*Component.cs||file:Assets/MyProject/Sources//*Components.cs
```

Then create a watcher task that monitor those files and run the generator when changed.

![image](https://user-images.githubusercontent.com/759989/178984149-01af2b81-4f60-45f1-a40d-6358cb947268.png)

```
dotnet
Genesis.CLI.dll generate --verbose  --project-path="$SolutionDir$" --config-file="unity_temp_config.json" --solution-path="$SolutionPath$"
$SolutionDir$\..\Genesis.CLI\
```