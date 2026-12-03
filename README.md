# Tuning Frame Generation

The game keeps drawing real frames and extra interpolated frames are added in between so motion looks smoother. It does this without LSFG dll files or wn-fg libraries.

Unlike other frame generation, this one follows VSYNC. Generated frames land on the refreshes the game would miss, so you can leave VSYNC on and still fill the screen.

![Frame Generation on, Dynamic, target 60 FPS. The HUD goes from 15 to 58](docs/sidebar-dynamic.jpg)

- Fixed caps the game at a fraction of the refresh rate (X2 or X3) and generates the missing frames. Uses less power and keeps a steady pace.
- Dynamic lets the game run uncapped and only generates the frames the display would otherwise repeat, up to the refresh rate. Uses more power, but you keep every extra real frame the game can produce.
- Dynamic can also aim at 30, 60, 90, 120, 144 or 165 when the screen is faster than that. The game is capped there and frames are only added up to that rate. In the picture the target is 60, the game is at 15 and the screen is at 58.

Open the sidebar while playing, pick Tuning FG and turn Frame Generation on. Quality is on that same panel. Use the system driver in Renderer Driver. A game runs one engine at a time: this one, LSFG, or WFG.
