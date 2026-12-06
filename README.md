*This project has been created as part of the 42 curriculum by sde-carv.*

# So_Long

## Description

**So_Long** is a 2D top-down tile-based adventure game built in C using the **MiniLibX** graphics library, inspired by Pac-Man. The player navigates through a 2D maze, collects every collectible item (`C`), and reaches the exit (`E`) in as few moves as possible while avoiding walls (`1`) and—in the bonus version—patrolling enemies.

### Key Features

- **Mandatory Features**:
  - **Map Parsing & Validation**: Verifies `.ber` maps are rectangular, enclosed by walls (`1`), contain valid characters (`0`, `1`, `C`, `E`, `P`), and have a valid solvable path via flood-fill.
  - **Character Movement**: Move with `W`, `A`, `S`, `D` or arrow keys; prints move count to stdout.
  - **Clean Window Management**: Handles `ESC` and window close button cleanly without memory leaks.
- **Bonus Features (`so_long_bonus`)**:
  - **Patrolling Enemies**: Touching a patrolling enemy ends the game.
  - **Animated Sprites**: Frame-based sprite animations for player and collectibles.
  - **On-Screen Move Counter**: Renders the current move counter directly inside the game window.

## Game & Validation Flowchart

```mermaid
flowchart TD
    Arg["./so_long maps/map.ber"] --> CheckExt["Validate .ber Extension & Read Map"]
    CheckExt --> Validate["Validate Shape, Walls, P/E/C Counts & Solvable Path"]
    Validate -->|Invalid| Error["Print Error & Free Resources"]
    Validate -->|Valid| InitWin["Initialize MiniLibX Window & XPM Sprites"]
    InitWin --> Render["Render Tile Map"]
    Render --> Event["Wait for Key / Loop Event"]
    Event -->|Move Key| Update["Update Position, Increment Moves, Collect 'C'"]
    Update --> WinLose{"On Exit with All 'C'?"}
    WinLose -->|Yes| ExitWin["Victory & Clean Exit"]
    WinLose -->|No| Render
    Event -->|ESC / Close| CleanExit["Free Sprites & Exit"]
```

## Instructions

### Prerequisites

- Linux (X11)
- `cc` (GCC or Clang)
- `make` (`GNU Make`)
- X11 & MiniLibX dependencies (`libx11-dev`, `libxext-dev`, `libbsd-dev`, `zlib1g-dev`)

### Compilation

1. Clone the repository:
   ```bash
   git clone https://github.com/Disaster-Loki/So_Long.git
   cd So_Long
   ```

2. Build mandatory or bonus binaries:
   ```bash
   make        # Builds ./so_long
   make bonus  # Builds ./so_long_bonus
   ```

### Execution

Run with a `.ber` map from `maps/`:
```bash
./so_long maps/map.ber
# or bonus version:
./so_long_bonus maps/map4.ber
```

## Resources

- [42Docs — MiniLibX Documentation](https://harm-smits.github.io/42docs/libs/minilibx)
- [Flood Fill Algorithm — Wikipedia](https://en.wikipedia.org/wiki/Flood_fill)
- [X PixMap (XPM) Format Specification](https://en.wikipedia.org/wiki/X_PixMap)

### AI Usage

AI tools were used occasionally to review flood-fill path validation edge cases and sprite animation timing, as well as to structure and update this `README.md` and flowchart. All game and rendering code was authored by `sde-carv`.
