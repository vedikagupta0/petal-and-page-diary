# Petal & Page Diary

A Pinterest-style daily journal that runs entirely in your browser. Write in a handwriting font, choose a paper, set a date style and mood, and decorate each page with stickers. You can draw them from built-in sets, make word stickers, or search Google Images (through Serper) and turn the results into die-cut stickers with the background removed.

Everything saves as you type, one page per day, in your own browser. There's no server, no account and no build step: the whole app is a single `index.html`.

## Features

- **Writing:** 25 fonts (handwritten, calligraphy, classic, typewriter), 12 ink colours, a size slider, 9 date styles, 14 moods
- **Paper:** 24 papers, from lined, dot grid and graph to pastels, gingham, polka, hearts, floral, vintage, kraft, sunset and starry night
- **Drawn stickers:** 61 in 9 sets (romance, botanical, sky, café, little friends, seasons, travel, doodles & words, desk & paper)
- **Word stickers:** your own words as a tag, speech bubble, highlighter, sticky note, washi, label maker or stamp
- **Picture search:** Google Images through [Serper](https://serper.dev), filtered to your topic (stickers, PNG cut-outs, aesthetic, clipart, drawings, photos)
- **Background removal:** a quick flood-fill cut-out for plain backgrounds, plus an optional AI cut-out ([@imgly/background-removal](https://github.com/imgly/background-removal-js)) for any photo
- **15 picture shapes:** die-cut, no frame, circle, oval, heart, star, scallop, flower, cloud, arch, hexagon, blob, polaroid, stamp, taped
- **Stickers on the page:** drag, resize, tilt, duplicate, bring to front, delete. Stickers always stay inside the page.
- **Days:** a list of saved days, a writing streak, and backup / restore to a JSON file

## Use it

### Option 1: GitHub Pages (recommended, works on your phone too)

1. Push this repo to GitHub.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, pick `main` and `/ (root)`, and save.
3. After a minute, your diary is live at `https://<your-username>.github.io/petal-and-page-diary/`.

### Option 2: Locally

Download `index.html` and double-click it. Picture search works best from GitHub Pages or a local server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Picture search setup (one time)

1. Sign up free at [serper.dev](https://serper.dev). The free tier includes 2,500 searches.
2. Copy your **API key** from the Serper dashboard.
3. In the diary, open **Stickers**, paste the key and press **Save**.

The key is stored only in your browser's `localStorage`. It is **never** written into this repo, so don't paste it into `index.html` or commit it anywhere.

## Where your diary is saved

- Pages and settings are in `localStorage` (keys starting with `pp:`).
- Sticker pictures are in IndexedDB (`petalpage` database).

Both belong to the browser and the site address you open the diary from. A diary opened from GitHub Pages and one opened as a local file are separate. Use **Days → Download backup** regularly, and **Restore** to move your diary to another browser or device.

## Notes

- Some websites block their images from being shown or edited elsewhere. The diary then falls back to Google's thumbnail of the picture. If a cut-out says the picture is blocked, save the image and drop it into **My stickers** instead.
- The AI cut-out downloads its model (about 40 MB) from the library's CDN the first time you use it.
- Fonts load from Google Fonts. Everything else is inline.

## Project structure

```
index.html   the whole app (HTML, CSS, JS, drawn stickers)
README.md
LICENSE
.nojekyll    serve as-is on GitHub Pages
```

## License

MIT for this project's code (see `LICENSE`). The optional AI background removal loads `@imgly/background-removal` at runtime, which has its own license (AGPL-3.0, with commercial licenses from IMG.LY). Check it before using this commercially.
