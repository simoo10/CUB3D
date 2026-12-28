# CUB3D

An early-stage 2D/raycasting maze project in C using MiniLibX, inspired by Wolfenstein 3D-style rendering. It parses a `.cub` scene file (wall texture paths, floor/ceiling colours, and a tile map with a player start position), validates the map, and renders a top-down minimap with the player and viewing direction in a 360×360 window.

> **Status:** work in progress. This version focuses on scene parsing, map validation, and minimap rendering with player movement/rotation; full textured 3D wall rendering is not finished yet (texture-path checking is currently disabled in `main.c`). A more complete Linux version lives in the separate `CUB3D_linux` repository.

## Features

- **`.cub` scene parsing**: north/south/east/west texture paths (`NO`, `SO`, `EA`, `WE`), floor and ceiling RGB colours (`F`, `C`), followed by the tile map (`1` = wall, `0` = empty, `N`/`S`/`E`/`W` = player start and facing direction).
- **Validation**: argument checking, map checking, texture identifier checks, and RGB colour validation (`map_check.c`, `textures_check.c`, `error.c`).
- **Minimap rendering** with MiniLibX images: walls, empty cells, player position, and a viewing-angle indicator (`draw.c`).
- **Player movement**: move relative to the current orientation and rotate the view with the arrow keys.

## Controls

| Key | Action |
| --- | --- |
| `W` / `S` | Move forward / backward relative to orientation |
| `A` / `D` | Strafe left / right |
| `←` / `→` | Rotate view by 15° |
| `ESC` | Quit |

(Keycodes are macOS MiniLibX values.)

## Tech Stack

- C (`-Wall -Wextra -Werror`)
- MiniLibX (linked with `-lmlx -framework OpenGL -framework AppKit`, so this version targets macOS)
- Small bundled helpers in `libft_utils/` (including `get_next_line`)

## Project Structure

| File | Role |
| --- | --- |
| `main.c` | Entry point, player initialisation, keyboard handling, MiniLibX loop |
| `cub3d.h` | Structures (`t_cub`, `t_player`, `t_data`), constants, prototypes |
| `fill_map.c` | Reading and filling the map/scene data |
| `map_check.c` | Map validation |
| `textures_check.c` | Texture identifiers and RGB colour checks |
| `draw.c` | Minimap and player/angle drawing |
| `error.c` | Error reporting |
| `libft_utils/` | `get_next_line` and string helpers |
| `map.cub` | Example scene file |
| `Makefile` | Build rules (`all`, `clean`, `fclean`, `re`) |

## Build & Run

MiniLibX must be installed and available to the linker (`mlx.h` is included but the library is not vendored in this repo).

```bash
make
./cub3d map.cub
```

## Example Scene (`map.cub`)

```text
NO ./path_to_the_north_texture
SO ./path_to_the_south_texture
EA ./path_to_the_east_texture
WE ./path_to_the_west_texture
F 220,100,55
C 225,30,77

111111111
10E000001
100000001
100000001
100000001
111111111
```

Replace the placeholder texture paths with real texture files when enabling texture rendering.
