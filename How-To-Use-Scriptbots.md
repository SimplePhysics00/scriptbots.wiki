This page assumes you have installed Scriptbots and launched it without errors. You should see a command prompt window, a GUI handling several options and actions, and a main window where the simulation takes place.

NOTE 1: Closing any one of these windows will close Scriptbots.

NOTE 2: Changing size of the main window to anything larger than it's default size will not work properly.

**Keybindings**

* [esc]: Naturally close Scriptbots and all associated windows.
* [tab]: Reset world. The world will reset to its random initial state, bots will be cleared and respawned up to 30, and the report record will be cleared.
* [p]: Toggle pause. All non-drawing elements of the sim are frozen when paused.
* [m]: Toggle fast mode. All drawing elements of the sim are frozen. The sim will continue to process everything else, effectively speeding up the sim to its maximum potential.
* [+]/[-]: These will speed up and slow down the simulation (respectively) by skipping drawing some frames. Similar to fast mode, but not as fast and changes are still visible (FPS is unsmoothed however)
* [k]/[l]: Switch layer visualization. These will cycle through all the available layers of the world which can be drawn. Presently includes plants, fruit, meat, hazard, terrain, and none.
* [z]/[x]: Switch agent visualization. These will cycle through all the available bot color schemes. Presently included RGB, stomach, temperature discomfort, vocalization volume, and none.
* [c]: Toggle closed world. A closed world will not add random bots and will not spawn random plants.
* [f]: Follow selected agent. The bot which is currently selected will always be centered in the main window.
* [o]: Follow oldest bot. The bot which has the highest age count will be centered in the main window.
* [g]: Follow best generation. The bot which has the highest generation count will be centered in the main window.
* [h]: Follow healthiest. The bot which has the highest amount of health will be centered in the main window.
* [delete]: Delete the selected bot.
* [>]/[<]: Zoom in and out (respectively). Effectively [shift]+[,] and [shift]+[.]
* [spacebar]: Activate player input in selected bot. A dedicated brain input will become 1 when the spacebar is hit or held.
* [w]: Activates manual drive mode if not active already. Once in manual drive mode, will increase speed on both left and right wheels and try to go straighter.
* [s]: Activates manual drive mode if not active already. Once in manual drive mode, will decrease speed on both left and right wheels.
* [a]: Activates manual drive mode if not active already. Once in manual drive mode, will increase left-turn tightness.
* [d]: Activates manual drive mode if not active already. Once in manual drive mode, will increase right-turn tightness.

**Context Menu**

Right-clicking anywhere in the main window world space will pull up a context menu, where several options can be accessed, including some with keybinds and others without.
* Control Selected: Toggles manual drive mode without changing custom wheel speeds (default speeds are zero on both wheels).
* Spawn Agents: Spawn 5 random agents into the world, regardless of closed state or number of agents already present.
* Spawn Herbivores: Spawn 5 random herbivorous agents into the world.
* Spawn Carnivores: Spawn 5 random carnivorous agents into the world.
* Delete Agent: Deletes selected agent from the world. Works exactly like [delete]
* Save World: Enables saving of the entire current status of the simulation for loading later or sharing. NOTE: you must give a valid file name to the command prompt, then hit enter. I recommend something with all caps and ending in .SCV
* Load World: Enables loading of a world and everything in it from a saved file. NOTE: you must give a valid, existent file name to the command prompt, then hit enter. If the file fails to load it should tell you in the command prompt.
* Enter Debug Mode: Toggles several bug-reporting features, including drawing lines of sight on the selected bot, command prompt reports of user interactions, and other development tools.
* Reset Agents: The world will reset to its random initial state, bots will be cleared and respawned up to 30, and the report record will be cleared. Works exactly like [tab].
* Exit: Naturally close Scriptbots and all associated windows. Works exactly like [esc].

**GUI Window**

Scriptbots now launches with a UI in a separate window that allows several features, most available with keystrokes or the right-click menu, but in a convenient graphically represented display.
* Closed World: Toggle closed world. A closed world will not add random bots and will not spawn random plants. Works exactly like [c].
* Pause: Toggle pause. All non-drawing elements of the sim are frozen when paused. Works exactly like [p].
* Load World: This button pulls up another window for loading a file from a given file name. Works similarly to the right-click menu's "Load World" function, but without bothering the command prompt.
* Save World: This button pulls up another window for saving the world to a file with the given file name. Works similarly to the right-click menu's "Save World" function, but without bothering the command prompt.
* New World: This button resets the world to its initial state and clears all bots, and spawns 30 new ones. Works exactly like [tab] and the right-click menu's "Reset Agents" function.

(WIP)