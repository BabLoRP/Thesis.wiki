# requirements.txt

Remember to add `pythonnet` at some point (not pre version!)
Works for Python 10.2 at least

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