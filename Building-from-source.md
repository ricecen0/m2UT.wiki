# REQUIREMENTS

- Windows 10 or 11
- .NET 10 SDK
- The project folder cloned using Git (or download the repository)

# BUILDING

1. `cd M2UT` (wherever you have stored the project, just `cd` to it)

2. Restore and build:

```powershell
dotnet restore .\M2UT.csproj
dotnet build .\M2UT.csproj -c Debug
```

3. The following files will be built:

```text
bin\Debug\net10.0-windows\M2UT.exe
bin\Debug\net10.0-windows\get-ffmpeg-latest.bat
```

## Publish single-file release build

The project includes a single-file publish profile at `Properties\PublishProfiles\FolderProfile.pubxml`.

Publish with:

```powershell
dotnet publish .\M2UT.csproj -p:PublishProfile=FolderProfile
```

The output will be at:

```text
bin\Release\net10.0-windows\win-x64\publish\
```