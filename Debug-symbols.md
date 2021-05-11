when debugging CS mods it would be useful to get file and line number in your exceptions stack trace like this:
```
Exception: test kian exception
  at NetworkDetective.Test.Factorial (Int32 n) [0x00025] in C:\Users\dell\source\repos\NetworkDetective\NetowrkDetective\NetworkDetectiveMod.cs:35 
  at NetworkDetective.Test.Factorial (Int32 n) [0x0000a] in C:\Users\dell\source\repos\NetworkDetective\NetowrkDetective\NetworkDetectiveMod.cs:32 
  at NetworkDetective.Test.Factorial (Int32 n) [0x0000a] in C:\Users\dell\source\repos\NetworkDetective\NetowrkDetective\NetworkDetectiveMod.cs:32 
  at NetworkDetective.Test.Factorial (Int32 n) [0x0000a] in C:\Users\dell\source\repos\NetworkDetective\NetowrkDetective\NetworkDetectiveMod.cs:32 
  at NetworkDetective.NetworkDetectiveMod.OnEnabled () [0x00001] in C:\Users\dell\source\repos\NetworkDetective\NetowrkDetective\NetworkDetectiveMod.cs:50 
```

To do this Load order tool V0.4.4+ ( [github](https://github.com/kianzarrin/LoadOrder/releases) | [steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2448824112) ) can launch the game in debug mode (uses debug mono and patches CO to load symbols).

![image](https://user-images.githubusercontent.com/26344691/117887599-a6ad4800-b2b9-11eb-9f30-9284afd827f5.png)

Modders need to also generate mdb file as explained below.

# Use Nuget Package"Mono.Unofficial.pdb2mdb" to generate MDB file:

mono cannot use pdb files. So we need to convert it to mdb file. Not every version of pdb2mdb.exe works for us. So follow these steps to convert pdb to mdb

use the following Nuget package:
```xml
<ItemGroup>
    <PackageReference Include="Mono.Unofficial.pdb2mdb" Version="4.2.3.4" />
</ItemGroup>
```

generate pdb-only debug symbols ( optionally use the path map to display relative path instead of absolute path):
```xml
<PropertyGroup>
    <DebugType>pdbonly</DebugType>
    <PathMap>$(MSBuildProjectDirectory)\=$(ProjectName)\</PathMap>
</PropertyGroup>
```
convert pdb2mdb in your post build script:
```xml
  <Target Name="DeployToModDirectory" AfterTargets="Build">
    <Delete Files="$(TargetPath).mdb" />
    <Exec Command=' "$(PkgMono_Unofficial_pdb2mdb)\tools\pdb2mdb.exe" "$(TargetPath)" ' />   
    <Copy SourceFiles="$(TargetPath).mdb" DestinationFolder="$(DeployDir)" />
    ...
```



