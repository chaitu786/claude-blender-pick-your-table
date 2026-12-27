# Pick your table in 3D

A concept restaurant website. Tap a floor, the roof lifts off, tap a table and look around in 360° before you book it.

![The restaurant opening up](docs/preview.jpg)

Made by [ARQIVANTA](https://www.instagram.com/arqivanta/) with Claude and Blender. The restaurant is invented, and so are its free and taken tables.

This repo is the free guide: how it works, the steps, the prompts and pseudocode. It does not contain the finished website's code. With the prompts, Claude can write your own version.

## Start here

| File | What you get |
|---|---|
| [STEPS.md](STEPS.md) | The full workflow, from the first picture to the reel |
| [PROMPTS.md](PROMPTS.md) | 9 prompts to copy into Claude Code |
| [PSEUDOCODE.md](PSEUDOCODE.md) | How each part works, in plain logic |
| [FIXES.md](FIXES.md) | What went wrong for us, and the fix |
| [pick-your-table-guide.pdf](pick-your-table-guide.pdf) | The guide as a PDF |

## The idea in short

The website looks like live 3D, but it plays pictures made in Blender. So a phone only has to show pictures, not draw a 3D scene.

1. **Outside.** One picture. Tap a floor.
2. **Flight.** 40 pictures play while the roof and upper floor lift away.
3. **Plan.** Two pictures per floor, sunset and night. A slider fades between them.
4. **Table view.** One 360° picture per table, opened with a small viewer.

## Please read

Sizes are chosen by eye for the picture. This is not a building plan. A qualified engineer and architect must design real work.

The text here is under the [MIT licence](LICENSE). The ARQIVANTA name and logo are not included in it.
