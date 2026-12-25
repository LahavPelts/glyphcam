# Glyphcam

Live camera to ASCII art, right in the browser.

**Try it:** https://lahavpelts.github.io/glyphcam/

![Glyphcam turning a picture of an autumn waterfall into colored text characters](assets/screenshot.jpg)

Glyphcam turns your camera feed or a photo into text characters. It is a single HTML file with no build step and nothing to install.

## Features

- Live camera with freeze and front/back flip
- Works with photos too
- Character sets: classic, fine (70 characters), binary, blocks, Hebrew, or your own
- Adjustable detail (30 to 180 characters wide) and contrast
- One ink colour, or colours taken from the picture
- White or dark paper
- Copy the result as text or save it as a PNG
- Remembers your settings in the browser

## Run it

Browsers only allow camera access on `https://` or `localhost`, so serve the folder locally:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000> and press **Start camera**.

## Put it online with GitHub Pages

1. Push `index.html` to the `main` branch.
2. In the repo, open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`.
4. Open the link GitHub shows once the site is ready.

## How it works

1. Each frame is shrunk so that one pixel equals one character.
2. Each pixel's brightness is calculated and adjusted for contrast.
3. The brightness picks a character, from light (`.`) to dense (`@`).
4. The characters are drawn on a canvas, up to about 16 times a second.

For your own character set, type the characters in order from lightest to darkest.

## Privacy

Video and photos are processed in your browser and are never uploaded. The page's only outside request is for its font, from Google Fonts.

## Troubleshooting

- **The camera won't start:** check the browser's camera permission, and that the address starts with `https://` or `http://localhost`.
- **No camera on this device:** press **Use a photo**.
- **Copied text looks skewed:** paste it somewhere that uses a monospaced font.
