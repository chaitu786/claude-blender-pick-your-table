# Steps

You need Claude Code, Python with Blender's `bpy` package, Node and FFmpeg. A graphics card is not required. The numbers point to the prompts in [PROMPTS.md](PROMPTS.md).

## 1. Plan the flow

Use prompt 1. Keep it to three taps: floor, table, look around.

**Check:** you can explain the whole website in one sentence.

## 2. Build and light the restaurant

Use prompts 2 and 3. Keep each floor and the roof in its own group, so you can lift them later.

**Check:** render a small, quick picture first. The full set took us over an hour without a graphics card.

## 3. Render the pictures

Use prompts 4 and 5. You need the outside, the 40-picture flight, each floor at sunset and at night, and one 360° picture per table.

**Check:** the last flight picture matches the plan exactly.

## 4. Get the button places

Ask Claude to work out where each table lands on the plan picture, as a share of its width and height. Buttons placed that way fit every screen size.

**Check:** every button sits on its table.

## 5. Build the website

Use prompt 6, and give Claude [PSEUDOCODE.md](PSEUDOCODE.md) as well.

**Check:** click through every floor and table, on a phone too.

## 6. Film it

Use prompt 7. Moving the page's clock one frame at a time keeps the film smooth on a slow computer.

**Check:** use prompt 9 to look at one picture per second.

## 7. Add the music

Use prompt 8, with a song you are allowed to use, such as one from Pixabay Music that is not marked "Content ID Registered".

**Check:** the drop lands on the moment the roof lifts.
