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
