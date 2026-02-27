# Running ArchLens step by step

- Clone `https://github.com/BabLoRP/ArchLens`
- Clone your repo
- In repo:
  - Create venv and activate (NOT Python 14! Python 12 and 10 works)
  - In venv run: `pip install -e "<path-to-local-archlens/src/python>"`
  - Run ArchLens setup (and if that doesn't work make a config file called `archlens.json`)
  - Run ArchLens open graph


# Developing ArchLens

Publish dotnet project:

`dotnet publish "<path-to-archlens>\src\c-sharp\Archlens.csproj" -o "<path-to-archlens>\src\python\src\.dotnet"`

This will add the output files, including the Archlens DLL, to the '.dotnet' folder so it is available from the cli.


# Extension

## Use local ArchLens

In virtual env where extension is going to run:

`pip install -e "<path-to-local-archlens/src/python>"`

This will automatically use the newest local ArchLens.

### REMEMBER

...to Build the .NET project (without a OutputType in the .csproj file). This makes a new DLL which is used by the CLI.


## Folder structure for Python projects

To get dependency-arrows and not just folders when running Python projects, there can only be one level of depth from where your VS Code is rooted to the source folder. Meaning `rootFolder` can only have depth 1, for instance: "src".


# Debugging C\#

In csproj, add `<OutputType>Exe</OutputType>`