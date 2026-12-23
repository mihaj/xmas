# Snow globe 🎄

An interactive 3D snow globe with a Christmas village, a greeting in English or Slovenian, and room for your own message. It is a single web page built with [Three.js](https://threejs.org/).

**Live:** https://xmas.mihajakovac.com

![The snow globe turning through a full day](preview.gif)

## Send a greeting

1. Open the page and type your message in the box at the bottom.
2. Press **Copy link** and send the link.

The message appears on the back of the banner; **Turn** swings the view round to it. You can also write the link by hand:

```
https://xmas.mihajakovac.com/?message=Happy%20holidays!
```

Messages can be up to 140 characters. Press Enter for a new line (`%0A` in a link); the banner holds up to four. Without one, the greeting is on both sides. The message is part of the link, so anyone who has the link can read it.

**Make GIF** turns the globe through a whole day with your message on the front of the banner, and gives you an animated GIF to download or share. Choose **For LinkedIn** for a smaller file that fits its limits. It is made in your browser; nothing is uploaded.

## Controls

| Action | What it does |
|---|---|
| Drag | Orbit around the globe |
| Scroll | Zoom in where you point |
| Double-click | Fly closer |
| Right-drag | Pan |
| Shake | Stir up the snow |
| Time slider, pause button | Set the time of day, or pause it |
| Focus | Show only the globe; tap or press Esc to bring the controls back |
| EN / SL | Switch the language of the page and the greeting |

The page starts in Slovenian if that is the browser's language, otherwise in English.

## Run it locally

There is nothing to build or install. Serve the folder with any web server, for example:

```
python -m http.server 8000
```

Then open http://localhost:8000. You need an internet connection, because Three.js loads from a CDN.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole page: markup, styles and the 3D scene |
| `preview.gif`, `preview.jpg` | Cover images for link previews |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | Icons |

Places to edit in `index.html`:

- `GREETINGS`: the text on the banner
- `UI_TEXT` and `TITLE`: the page texts in both languages
- the `og:` and `twitter:` tags at the top: link previews. Their image addresses are absolute, so update them if the site moves.

The preview images are recordings of the scene and do not update when the page changes.

## Deployment

Every push to `main` is published to Azure Static Web Apps by the workflow in `.github/workflows`.
