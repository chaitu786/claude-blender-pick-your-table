# Prompts

Use these in Claude Code, in order. Change the words in [brackets].

### 1. The idea

> I want a website for a [restaurant] where people [pick a table by looking around from it]. Show the building from outside, then lift the roof off to show the plan from above, then open a 360° view. Suggest a simple flow with at most three taps before the view opens.

### 2. The building

> Write a Python script for Blender's bpy module that builds a [two-storey lakeside restaurant] from code. No downloaded models or textures. Put the ground floor, upper floor, roof, deck and landscape in separate collections, so I can hide or lift each one. Keep every table in one list with its number, position and seats.

### 3. The light

> Make it dusk. Use a warm horizon with stretched clouds, warm lamps over each table, thin light strips under the roof and deck, and a lake that reflects all of it. Render a small, quick test and look at it before you change anything.

### 4. The flight

> Render a 40-frame flight from the front view to straight above. The roof lifts first, then the upper floor, and both must be out of the picture before the camera passes them. The last frame must match the plan picture exactly.

### 5. The 360° views

> Put a panoramic camera at eye height for a seated guest at tables [04, 08, 11, 12, 16]. Render equirectangular pictures, 4096 by 2048.

### 6. The website

> Build the page in plain HTML, CSS and JavaScript with no libraries. The stage is always square and every size scales with it. Play the 40 pictures as the flight, and blend neighbours so it stays smooth. Write a small WebGL viewer for the 360° pictures with drag and a compass. Add a slider from sunset to night that fades between two renders.

### 7. The film

> Film the page with Playwright. Replace the page's clock so that each step is 1/30 of a second, and save one picture per step. Read the cursor's moves, clicks and drags from a JSON file. Draw a large cursor and a ring on each click.

### 8. The music

> Find the tempo and the drop of [song.mp3]. Move the clicks in the cursor script so the drop lands on the moment the roof lifts. Cut the music for a quarter of a second just before it.

### 9. The check

> Make a contact sheet with one picture for every second of the film. Look at it and list everything that is black, cut off, hard to read or in the wrong order. Fix those, then film again.
