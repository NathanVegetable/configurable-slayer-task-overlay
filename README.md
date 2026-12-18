# Configurable slayer task overlay

A RuneLite plugin that lets you configure information to be shown when given slayer tasks.

# Features

- Overlay box with information configurable by the user. Newlines created bullet points in the overlay
- Configurable world icons for each slayer task (right-click world map to set a new location or reset to default).
  - World icons are "focusable", meaning that clicking the icon will take you to the location on the map like quest helper and clue scroll plugins
  - Compatible with "Shortest Path" plugin
  - Automatically hides the information box when you are in the area of your current slayer task
  - Placing the world icon inside a dungeon will produce an icon both inside the dungeon and outside the dungeon entrance to easily navigate
- Debugging to inspect what the overlay and world icons looks like for a task

# Showing your task again

The overlay, map icon and Shortest Path route hide after the timeout, or when you reach or start fighting your task. To bring them back:

- `::slayertask` turns the guidance on or off. It shows the guidance even if you are already at your task.
- `!task` (from RuneLite's Slayer plugin) brings back hidden guidance and restarts the timeout, just like checking your slayer gem. It does nothing if you are already at or fighting your task.

# Screenshots

Basic functionality of plugin:

<p align="center">
  <img src="assets/zombies-detailed.png" width="90%" alt="Plugin showcase"/>
</p>

Gif showing functionalities:

<p align="center">
  <img src="assets/show-shortest-path-better.gif" width="90%" alt="Debug GIF"/>
</p>
