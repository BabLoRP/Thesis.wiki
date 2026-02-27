# Running ArchLens step by step

- Clone BabLoRP/ArchLens
- Copy ArchLens DLL to a known location (like desktop)
- In BabLoRP/ArchLens repo:
  - Add path to ArchLens DLL in `clr.AddReference` in `cli_interface.py` (WITHOUT .dll)
- Clone your repo
- In repo:
  - Create venv and activate (NOT Python 14! Python 12 and 10 works)
  - `pip install -e "<path-to-local-archlens/src/python>"`
  - `pip install pythonnet`
  - Run ArchLens setup


# Developing ArchLens

Build dotnet project:

`dotnet build "<path-to-archlens>\src\c-sharp\Archlens.csproj" -o "<path-to-archlens>\src\python\src\dotnet"`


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