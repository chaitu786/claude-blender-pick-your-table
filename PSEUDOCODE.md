# Pseudocode

This is the logic, not finished code. Paste a part into Claude Code and ask for it in your own project.

## The page

```text
remember: view (outside, flight or plan), floor, night (0 to 1), open table, booked table

when a floor is tapped:
    if we are outside: play the flight forwards, then show the plan
    otherwise: fade to that floor
when "Outside" is tapped:
    close the table window, play the flight backwards
when a table is tapped:
    open its window with its name, seats and 360° picture
when the slider moves:
    night = slider value, fade the night picture over the sunset one
when "Book this table" is tapped:
    mark the table as yours (connect your real booking system here)
```

## The flight

```text
load all 40 pictures before starting
for every screen refresh:
    position = time passed / flight time, as a place between picture 1 and 40
    draw the picture just before that place
    draw the next picture on top, see-through by how far we are between the two
```

## Smooth movement

```text
every moving thing is a number with a target
for every screen refresh:
    move each number part of the way to its target
    show the result (see-through amount, size or place)
```

## The 360° viewer

```text
for every pixel in the window:
    work out the direction it looks in from the turn, tilt and lens angle
    direction -> place across and down on the flat 360° picture
    show the colour found there
when dragging: change turn and tilt, and keep turning a little after letting go
```

## The Blender scene

```text
keep all tables in one list: number, place, seats
build each part in its own group: ground, ground floor, upper floor, roof, deck
for each flight picture:
    lift the roof first, then the upper floor
    move the camera from the front to straight above
for each table view:
    put a 360° camera at a seated guest's eye height
```

## The film

```text
replace the page's clock with our own
for each frame:
    move the clock on by 1/30 of a second
    move the cursor, click or drag as planned
    save a picture
join the pictures with the music
```
