# Krea 2 Style Library

A browser app for building Krea 2 image prompts from a library of 363 art styles in nine categories: Anime, Cartoon, Comics, Drawing, Photography, Film, Design, Digital Painting and Painting.

Pick a style, say what the picture shows, and copy the finished prompt into Krea 2.

## What it does

- **Browse and search** styles by name, artist, technique or frame number. Every style is a numbered frame on a contact sheet.
- **Subject bar**: type what the image shows once and it is added to every style you copy.
- **Prompt preview**: the bar at the bottom shows the finished prompt for the frame you point at, with each part marked.
- **Shortcuts**: reusable bits of text (a character sheet layout is included) that you switch on to add to the end of every prompt.
- **Compare**: pick two to four styles and see them side by side with their pictures, using one subject for all of them.
- **Your own styles**: add, edit and delete styles and categories.
- **Random**: spins through the styles on screen and opens the one it stops on.
- **Size**: a slider sets how large the style cards are.
- **Examples**: some styles come with a built-in example picture showing the look. Select the large picture of an open style to zoom in.
- **Pictures**: attach images you made with a style, choose one as the style's thumbnail, and browse them all in the Gallery.
- **Saved prompts**: keep full prompts that worked, tag them, and find them later by tag, star or search.
- **How this works**: a short illustrated guide, opened from the button at the top right.

## Where your changes are saved

Everything you add (styles, favorites, shortcuts, saved prompts and pictures) is stored in your own browser on your own device. Nothing is uploaded, and nobody else sees it. Clearing the browser's site data for this page removes it.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: page, styling and code |
| `prompts.json` | The built-in style list, one style per line |
| `banner.jpg` | The banner picture at the top of the page |
| `examples/` | Built-in example pictures for styles, with small versions in `examples/t/` |
| `favicon-32.png`, `icon-192.png`, `apple-touch-icon.png` | Tab, bookmark and home-screen icons |

To change the built-in styles for everyone, edit `prompts.json`. Each line holds a style's category, name and prompt text.

## Running it yourself

The app has no build step and no server code. Host the files on any static web host, such as GitHub Pages. Opening `index.html` straight from a folder on disk does not work, because browsers block the page from loading `prompts.json` that way.

## Credits

The original 286 styles are based on the [Krea 2 Styles / Wildcards list](https://www.reddit.com/r/StableDiffusion/comments/1uzdj7o/krea_2_styles_wildcards_txt/) shared on r/StableDiffusion. Thank you to the person who put that list together and published it.
