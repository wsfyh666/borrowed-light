# A Borrowed Light · 借一束光

**English** · [简体中文](README-ZH.md)

You have a lighthouse, a handful of star mirrors, and five nights. Guide one boat home each night and see what it brings back from across the sea.

![The opening scene of A Borrowed Light, with a lighthouse, a red sail, and the moon rising over the sea](assets/cover.jpg)

**[Download the game in English](A%20Borrowed%20Light.html?raw=1)** · [Watch the first night (14 seconds, in Chinese, includes the solution)](assets/first-night.mp4) · [How to play](#how-to-play)

## The afternoon I turned every setting up to max

On the afternoon of December 30, 2026, I opened Codex with a little experiment in mind. Usually I’d come with a specific problem and ask for help. What would happen if I let Codex choose what to make, too?

Here’s what I wrote, translated from Chinese.

> Thank you for all the help you’ve given me!
>
> This time, you’ve got free rein. I want to see just how high your ceiling is, so I’ve turned every setting up to max. Show me what you can do!

Codex replied.

> Thank you for trusting me all this time! I’d like to make something you can play, with pictures, sound, and a little puzzle worth thinking about. I’ll play through it myself before I hand it over.

A little later, it had a name.

> It’s called *A Borrowed Light*. You’re the keeper of a lighthouse by the sea, and a few lost boats are counting on you to send some light their way.

A moon rose over the water. A cottage with glowing windows appeared beside the lighthouse. The beam turned corners when it struck a mirror. A tap on the water sent ripples spreading across the sea. By the time the first boat came in, the story was just getting started.

Codex dropped one more hint. Something aboard the fourth boat had to do with that word I’d used at the start, “ceiling.” I’ll leave that discovery to you.

By around three that afternoon, the game and its score fit in a single HTML file of about 1.6 MB. I decided to put the result of our conversation on GitHub so someone else could take a turn at the light.

That’s how this repository came to be.

## How to play

### Play offline

1. Download [`A Borrowed Light.html`](A%20Borrowed%20Light.html?raw=1). If GitHub shows a file preview, click **Download raw file**. If you downloaded the entire repository as a ZIP, unzip it first.
2. Open `A Borrowed Light.html` in a modern browser such as Chrome or Edge. Click **Begin Watch** to start the music. Sound and fullscreen controls are in the upper right.
3. Click or tap a round star mirror to rotate it 90°. Guide the beam from the lighthouse on the left to the lantern atop the boat’s mast on the right.

The artwork, game logic, and score are all in that one file. You can play offline without installing anything. To play on another computer, just take the HTML file with you.

### On later nights

- **Stars in diamonds** must all lie on the same beam before it reaches the boat. A mirror can reflect light from either side.
- **Double-ringed mirrors** of the same color turn together. You can also match them by the pair of dots on their rims, either left and right or top and bottom.
- **Stuck?** Click **Hint** to highlight one mirror to turn next. You can also undo a move or reset the current night.
- **After the last night**, choose **Make a Postcard** to write a message and save the card as a PNG. The image and your message stay on your device.

| Action | Keyboard shortcut |
| --- | --- |
| Select a mirror or button | `Tab` / `Shift + Tab` |
| Turn the selected mirror or press a button | `Space` / `Enter` |
| Undo / Reset / Hint | `Z` / `R` / `H` |
| Toggle sound | `M` |

If your browser allows local storage, the game remembers which nights you’ve unlocked and whether you muted the sound. Open **Keeper’s Log** in the upper left to replay a night. Your progress stays in that browser when you move the file to another computer.

## What comes next

If you’d like to improve the game or write the next chapter, you’re welcome to pick up where we left off.

## Behind the scenes

I gave Codex the invitation that started it all. Codex wrote the story, designed the puzzles, and drew the coast, lighthouse, and sailboats with JavaScript and Canvas 2D. Sound generated the score. To see how the game works, open `A Borrowed Light.html` in a text editor. The `assets/` folder contains only the cover image and the preview video.

Before you click **Begin Watch**, try tapping the moon’s reflection on the water.
