Let's implement this in a clean modular way while preserving your movement logic. Here's how to properly integrate the move_square() │




```bash
functionality:
so_long/
│
├── Makefile
│
├── maps/
│    └── map.ber
│
├── includes/
│    └── so_long.h
│
├── src/
│    ├── game/               # Core game logic
│    │   ├── state.c         # Game state management (keys, player position, etc.)
│    │   ├── logic.c         # Game rules and win/lose conditions
│    │   └── game.h          # Game-specific structures and prototypes
│    ├── events/             # Input handling
│    │   ├── input.c         # Key press/release handlers
│    │   ├── hooks.c         # MLX hook setup and management
│    │   └── events.h        # Event-related structures and prototypes
│    ├── graphics/           # Rendering
│    │   ├── draw.c          # Map and sprite drawing
│    │   ├── assets.c        # Texture loading/management
│    │   └── graphics.h      # Graphics-related structures and prototypes
│    ├── shapes/             # Geometric shapes and utilities
│    │   ├── square.c        # Square-related functions
│    │   └── shapes.h        # Shape-related structures and prototypes
│    └── utils/              # Utility functions
│        ├── errors.c        # Error handling/cleanup
│        └── utils.h         # Utility function prototypes
│
└── README.md                # Project documentation
```

1. shapes/shapes.h

```c

#ifndef SHAPES_H
# define SHAPES_H

typedef struct s_point {
    int x;
    int y;
} t_point;

typedef struct s_square {
    t_point top_left;
    t_point top_right;
    t_point bottom_right;
    t_point bottom_left;
} t_square;

t_square    create_square(t_point tl, t_point tr, t_point br, t_point bl);
void        move_square(t_square *square, int keycode, int window_w, int window_h);

#endif
```
2. shapes/square.c

```c

#include "shapes/shapes.h"

static int get_movement_step(int keycode)
{
    const int step = 5;  // Could come from config.h
    
    if (keycode == KEY_LEFT || keycode == KEY_A)
        return -step;
    if (keycode == KEY_RIGHT || keycode == KEY_D)
        return step;
    return 0;
}

void move_square(t_square *square, int keycode, int window_w, int window_h)
{
    int dx = get_movement_step(keycode);
    int dy = 0;

    // Vertical movement
    if (!dx)
    {
        if (keycode == KEY_UP || keycode == KEY_W)
            dy = -5;
        else if (keycode == KEY_DOWN || keycode == KEY_S)
            dy = 5;
    }

    // Original boundary check logic with parameters
    int new_tl_x = square->top_left.x + dx;
    int new_tl_y = square->top_left.y + dy;
    int width = square->top_right.x - square->top_left.x;
    int height = square->bottom_left.y - square->top_left.y;

    if (new_tl_x >= 0 && new_tl_x + width <= window_w)
    {
        square->top_left.x = new_tl_x;
        square->top_right.x = new_tl_x + width;
        square->bottom_left.x = new_tl_x;
        square->bottom_right.x = new_tl_x + width;
    }

    if (new_tl_y >= 0 && new_tl_y + height <= window_h)
    {
        square->top_left.y = new_tl_y;
        square->top_right.y = new_tl_y;
        square->bottom_left.y = new_tl_y + height;
        square->bottom_right.y = new_tl_y + height;
    }
}
```
3. events/input.c

```c

#include "events/events.h"
#include "game/game.h"

void handle_input(t_game *game, int keycode)
{
    if (keycode == KEY_ESC)
        close_game(game);
    else if (keycode == KEY_LEFT || keycode == KEY_RIGHT || 
            keycode == KEY_UP || keycode == KEY_DOWN)
    {
        move_square(&game->squares[0], keycode, 
                   WINDOW_WIDTH, WINDOW_HEIGHT);
    }
    else if (keycode == KEY_W || keycode == KEY_A || 
            keycode == KEY_S || keycode == KEY_D)
    {
        move_square(&game->squares[1], keycode, 
                   WINDOW_WIDTH, WINDOW_HEIGHT);
    }
}
```
4. game/game.h (partial)

```c

// Add these to your existing game.h
# define WINDOW_WIDTH 600
# define WINDOW_HEIGHT 300
# define KEY_LEFT 65361
# define KEY_RIGHT 65363
# define KEY_UP 65362
# define KEY_DOWN 65364
# define KEY_W 119
# define KEY_A 97
# define KEY_S 115
# define KEY_D 100
```
Key advantages of this structure:

* Decoupled Modules: Shapes don't need to know about MLX or window management
* Configurable Boundaries: Window dimensions passed as parameters
* Reusable Code: move_square() can work with any window size
* Clear Responsibility:
* Shapes: Geometry manipulation
* Events: Input handling
* Game: Coordinates everything

Flow Visualization:

```mermaid

sequenceDiagram
    participant Input
    participant Game
    participant Shapes
    participant Window
    
    Input->>Game: Key pressed (KEY_RIGHT)
    Game->>Shapes: move_square(square, KEY_RIGHT, 600, 300)
    Shapes->>Shapes: Calculate new position
    Shapes->>Shapes: Check against 600x300 bounds
    Shapes-->>Game: Updated square position
    Game->>Window: Render new position
```
This maintains your original movement logic while making it more maintainable through:

* Clear separation of concerns
* Parameterized window dimensions
* Centralized key code definitions
* Independent testable components