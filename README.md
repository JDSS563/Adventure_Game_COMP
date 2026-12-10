# Adventure Game

An interactive, console-based text adventure written in C#. Explore rooms,
collect items, use keys and mechanisms, defeat a goblin, and recover the
Treasure to win.

## Requirements

- Windows 10 or later
- [.NET 11 SDK](https://dotnet.microsoft.com/download/dotnet/11.0)
- A terminal or command prompt
- Visual Studio or Visual Studio Code (optional)

To confirm that the .NET SDK is installed, run:

```powershell
dotnet --version
```

The reported version should support the `net11.0` target framework.

## Build

From the repository root, restore dependencies and build the game:

```powershell
dotnet restore
dotnet build
```

To make a release build instead:

```powershell
dotnet build -c Release
```

## Run

Run the game directly from the repository root:

```powershell
dotnet run
```

You can also build the game first and run the executable:

```powershell
dotnet run --project Adventure_Game_COMP.csproj
```

Or run the generated executable:

```powershell
.\bin\Debug\net11.0\Adventure_Game_COMP.exe
```

In Visual Studio, open `Adventure_Game_COMP.slnx`, set
`Adventure_Game_COMP` as the startup project if necessary, and press
`F5` or select **Start**.

## Play

Enter commands at the `>` prompt:

| Command | Example | Purpose |
|---|---|---|
| `LOOK` | `LOOK` | Inspect the current room |
| `GO` | `GO EAST` | Move north, south, east, or west |
| `TAKE` | `TAKE Lamp` | Pick up an item |
| `DROP` | `DROP Lamp` | Drop an item |
| `INVENTORY` | `INVENTORY` | View carried items |
| `USE` | `USE Lamp` | Use an item |
| `USE ... ON ...` | `USE Weapon ON Goblin` | Use an item on a target |
| `OPEN` | `OPEN Treasure Chest` | Open a door or chest |
| `INTERACT` | `INTERACT Lever` | Activate a mechanism |
| `QUIT` | `QUIT` | Exit the game |

Recover the Treasure and carry it to win. Keep a lit Lamp or remain in a lit
room: in darkness, a Grue may defeat you.

## Run the tests

From the repository root:

```powershell
dotnet test tests\AdventureGame.Tests\AdventureGame.Tests.csproj
```