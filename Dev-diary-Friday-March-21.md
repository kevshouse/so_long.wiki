# Arrh, it won't compile, 
##  and what's new anyway?
## Terminal session
```bash
% make re
Cleaning up object files ...
rm -rf obj
Removing executable ...
rm -f so_long
Compiling src/game/game_init.c...
gcc -Wall -Wextra -Werror -Iincludes -Ilib/mlx_linux -g -c src/game/game_init.c -o obj/game/game_init.o
Compiling src/game/game_cleanup.c...
gcc -Wall -Wextra -Werror -Iincludes -Ilib/mlx_linux -g -c src/game/game_cleanup.c -o obj/game/game_cleanup.o
Compiling src/events/input.c...
gcc -Wall -Wextra -Werror -Iincludes -Ilib/mlx_linux -g -c src/events/input.c -o obj/events/input.o
Compiling src/graphics/render.c...
gcc -Wall -Wextra -Werror -Iincludes -Ilib/mlx_linux -g -c src/graphics/render.c -o obj/graphics/render.o
Compiling src/shapes/square.c...
gcc -Wall -Wextra -Werror -Iincludes -Ilib/mlx_linux -g -c src/shapes/square.c -o obj/shapes/square.o
Compiling src/utils/errors.c...
gcc -Wall -Wextra -Werror -Iincludes -Ilib/mlx_linux -g -c src/utils/errors.c -o obj/utils/errors.o
Compiling src/main.c...
gcc -Wall -Wextra -Werror -Iincludes -Ilib/mlx_linux -g -c src/main.c -o obj/main.o
Linking so_long...
gcc  obj/game/game_init.o  obj/game/game_cleanup.o  obj/events/input.o  obj/graphics/render.o  obj/shapes/square.o  obj/utils/errors.o  obj/main.o -o so_long -Llib/mlx_linux -lmlx -lXext -lX11 -lm
/usr/bin/ld: obj/graphics/render.o: in function `render_frame':
/home/keanders/Documents/sandcastles_at_c_side/orbit_1/so-long/so_long_modular/src/graphics/render.c:59: undefined reference to `draw_dolphin'
/usr/bin/ld: /home/keanders/Documents/sandcastles_at_c_side/orbit_1/so-long/so_long_modular/src/graphics/render.c:61: undefined reference to `draw_square'
/usr/bin/ld: /home/keanders/Documents/sandcastles_at_c_side/orbit_1/so-long/so_long_modular/src/graphics/render.c:62: undefined reference to `draw_square'
/usr/bin/ld: /home/keanders/Documents/sandcastles_at_c_side/orbit_1/so-long/so_long_modular/src/graphics/render.c:63: undefined reference to `swap_buffers'
collect2: error: ld returned 1 exit status
make: *** [Makefile:19: so_long] Error 1


```



### Diagnostic DeepSeek chat therapy.
The linker errors indicate that several functions declared in your headers are not implemented. Here's the breakdown:

### Failing Files/Functions:
draw_dolphin (called in render_frame):

Declaration: Exists in graphics/graphics.h

Issue: The actual implementation is named draw_dolphin_to_buffer in graphics/render.c, causing a mismatch.

draw_square (called in render_frame):

Declaration: Exists in graphics/graphics.h

Issue: No implementation found in any source file.

swap_buffers (called in render_frame):

Declaration: Exists in graphics/graphics.h

Issue: No implementation found in any source file.

### Fixes Needed:
1. Rename draw_dolphin_to_buffer to draw_dolphin
In graphics/render.c, change:

```c

void draw_dolphin_to_buffer(t_game *game)
```
to:

```c

void draw_dolphin(t_game *game)
```
Update the call in render_frame if necessary.

2. Implement draw_square Function
Add this to shapes/square.c:

```c

void draw_square(t_game *game, t_square *square, int color)
{
    // Draw lines between each corner of the square
    mlx_pixel_put(game->mlx, game->win, square->tl.x, square->tl.y, color);
    mlx_pixel_put(game->mlx, game->win, square->tr.x, square->tr.y, color);
    mlx_pixel_put(game->mlx, game->win, square->br.x, square->br.y, color);
    mlx_pixel_put(game->mlx, game->win, square->bl.x, square->bl.y, color);
    // Add line drawing logic between points for full square rendering
}
```
3. Implement swap_buffers Function
Add this to graphics/render.c:

```c

void swap_buffers(t_game *game)
{
    // Example: Swap front and back buffers if using double buffering
    void *temp = game->buffers[0];
    game->buffers[0] = game->buffers[1];
    game->buffers[1] = temp;
    // Update buffer_data pointer if necessary
    game->buffer_data = mlx_get_data_addr(game->buffers[0], &game->bpp, &game->size_line, &game->endian);
}
```
Summary:
Mismatched Names: Correct function names to match declarations.

Missing Implementations: Add the missing functions (draw_square, swap_buffers).

Double-Check: Ensure all functions declared in headers have corresponding implementations in your source files.

After applying these fixes, recompile the project to resolve the linker errors.

***
## Indeed, after making the above alterations, the project code now compiles.
### However,
Running the so_long binary executable presents the user with a blank black window.
![image](https://github.com/user-attachments/assets/93c7d36a-e9d6-4f9b-a7cc-9d63cd58a116)
### As far as I can tell, any keyboard press will cause the window to close.
# Using DeepSeek as a Static Analyser

The issue arises because the squares aren't fully drawn, and the Expose event isn't handled to trigger rendering. Here's how to fix it:

Fix square drawing: The current code only draws corner pixels. Use line-drawing functions to connect the corners.

Handle Expose event: Add an expose hook to redraw when the window is resized or needs refresh.

Initial render call: Trigger render_frame once after initialization.

Here are the necessary changes:

Step 1: Update draw_square to draw lines between corners

```c

void draw_square(t_game *game, t_square *square, int color)
{
    // Draw lines between all four corners
    draw_line(game, square->tl.x, square->tl.y, square->tr.x, square->tr.y, color);
    draw_line(game, square->tr.x, square->tr.y, square->br.x, square->br.y, color);
    draw_line(game, square->br.x, square->br.y, square->bl.x, square->bl.y, color);
    draw_line(game, square->bl.x, square->bl.y, square->tl.x, square->tl.y, color);
}
```
Add line-drawing function (Bresenham's algorithm implementation):

```c

void draw_line(t_game *game, int x0, int y0, int x1, int y1, int color)
{
    int dx = abs(x1 - x0);
    int dy = -abs(y1 - y0);
    int sx = x0 < x1 ? 1 : -1;
    int sy = y0 < y1 ? 1 : -1;
    int err = dx + dy;
    
    while (1) 
    {
        mlx_pixel_put(game->mlx, game->win, x0, y0, color);
        if (x0 == x1 && y0 == y1) break;
        int e2 = 2 * err;
        if (e2 >= dy) 
        {
            err += dy;
            x0 += sx;
        }
        if (e2 <= dx) 
        {
            err += dx;
            y0 += sy;
        }
    }
}
```
Step 2: Modify setup_hooks to handle Expose events:

```c

void setup_hooks(t_game *game)
{
    mlx_hook(game->win, KeyPress, KeyPressMask, handle_input, game);
    mlx_hook(game->win, DestroyNotify, StructureNotifyMask, close_game, game);
    mlx_expose_hook(game->win, (void *)render_frame, game); // Add expose hook
}
```
Step 3: Call render_frame after initialization in main:

```c

int main(void)
{
    t_game game;
    init_game(&game);
    setup_hooks(&game);
    render_frame(&game); // Initial render
    mlx_loop(game.mlx);
    return 0;
}
```
Step 4: Remove incorrect expose hook in move_square:

```c

void move_square(t_square *square, int keycode, t_game *game)
{
    // ... (movement calculations)
    
    // Remove this line:
    // mlx_expose_hook(game->win, mlx_expose_hook, game);
    
    render_frame(game); // Directly trigger redraw after movement
}
```
Additional fixes needed:

Add the line-drawing function prototype to your headers:

```c

void draw_line(t_game *game, int x0, int y0, int x1, int y1, int color);
```
Ensure buffer clearing and dolphin drawing work correctly (verify image loading).

These changes will:

Draw complete squares using lines

Handle window expose events properly

Ensure initial rendering occurs

Remove incorrect event handling in movement

The window should now show two squares (one red, one green) that can be moved with arrow/WASD keys, and the dolphin image if properly loaded. 