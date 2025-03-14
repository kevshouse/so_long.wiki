```bash
find . -type d | sed -e "s/[^-][^\/]*\// |/g" -e "s/|\([^ ]\)/|-\1/"
```
Gives:
```bash 
keanders@c1r4s2 ~/Documents/sandcastles_at_c_side/orbit_1/so-long/so_long_modular
 % find . -type d | sed -e "s/[^-][^\/]*\// |/g" -e "s/|\([^ ]\)/|-\1/"
.
 |-maps
 |-includes
 |-src
 | |-game
 | |-events
 | |-graphics
 | |-shapes
 | |-utils
 |-lib
 | |-mlx_linux
 | | |-.github
 | | | |-workflows
 | | |-test
 | | |-obj
 | | |-.git
 | | | |-refs
 | | | | |-heads
 | | | | |-tags
 | | | | |-remotes
 | | | | | |-origin
 | | | |-objects
 | | | | |-pack
 | | | | |-info
 | | | |-info
 | | | |-logs
 | | | | |-refs
 | | | | | |-heads
 | | | | | |-remotes
 | | | | | | |-origin
 | | | |-hooks
 | | |-man
 | | | |-man3
 | | | |-man1
 |-obj
keanders@c1r4s2 ~/Documents/sandcastles_at_c_side/orbit_1/so-long/so_long_modular




```