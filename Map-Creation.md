**If you have a good map, and would like to have it in the game, [open up an issue](https://github.com/josefnpat/judgement-arena/issues/new)!**

## Using the editor

1. Download and unzip the .love file into a working directory.

        mkdir working && cd working
        unzip JA_v40-\[f72402b\].love

2. Rename the folder to "src"

        cd ..
        mv working src

3. In the "src/assets/maps" folder, duplicate the "blank" directory to what you want the map to be named in a raw sense. (e.g. "

        cp src/maps/blank src/maps/example -r

4. Edit the map info (src/maps/example/info.lua) file to contain your full map name, a short description of the map, and your name as the author. For example:

        return {
          name = "Example Map",
          notes = "This is an example map.",
          suggested_players = 4,
          author = "Wiki Guide Editor",
        }`

5. Run the "src" folder on your [love binary](http://love2d.org).

        love src/

6. Find the map you made, open debug mode (Left-Shift+`) and press "e"

![Debug mode on the choose map state](http://i.imgur.com/8EpDHWK.png)

7. Disable debug mode (Left-Shift+`) and you are now in the map editor.

![Map Editor State](http://i.imgur.com/hrlrY7Y.png)

##Commands:

* LMC - Place current tile at mouse position.
* RMC - Place spawn point or rotate current spawn point.
* R,G,B - Select hue
* Mouse wheel - Adjust current hue.
* I - Load color of tile mouse is above.
* S - Save map.
* 1-16 - Select different tile.
* 0 - Select open area.

##Notes:

* To see map changes in-game, you will need to restart the game.
* Corridors must be two units wide.
* There must be at least four spawn points.
* When players start the map, they will be placed in the first four spawn points in order. When they respawn, they will be placed randomly.
* The current texture you are using is in the upper right.
* The current color you are using is in the lower right.
* The window is re-sizable.
* There are currently 16 textures. Using the numbers, you can select the first nine textures. To select the rest, hold shift to add 10 to the index. e.g. To select texture 16, you would hold shift and 6.
* Angles must intersect on the sides, not just the corners. This makes sure you can't see or shoot through them.
* Players must be enclosed entirely in the arena.
* Long hallways & Large areas are discouraged due to max raycasting length.