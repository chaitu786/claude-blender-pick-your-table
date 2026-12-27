# What went wrong, and the fix

| What we saw | Why | Fix |
|---|---|---|
| Windows had a dark ring, and turned black at an angle | A glass pane with a refraction-based reflection behaves like a solid block from the inside | Mix clear and glossy by viewing angle instead |
| Stone stretched into stripes on the side walls | The pattern was laid out for walls that face the front | Use x + y as the sideways direction, so it fits any straight wall |
| Lamps hid the tables from above | They hang between the camera and the table | Keep lamp shades in their own collection and hide them, but leave their light on |
| The 360° view was black | WebGL needs clamped edges for sizes that are not a power of two | Set both wrap settings to `CLAMP_TO_EDGE` |
| The lake view showed through while changing floors | Two half-clear pictures were on top of each other | Keep the lower picture solid and fade only the upper one |
| "Outside" did nothing at the end of the film | The table window was still open and caught the click | Close the window first, then click |
