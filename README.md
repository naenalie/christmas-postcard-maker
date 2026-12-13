# Kartu Pos Natal · Christmas Postcard Maker

A Christmas postcard maker that runs entirely in the browser. Visitors drop their own photos into stamp frames, write a message in handwritten fonts, decorate the card with stickers, and save it as an image or as a short vertical video opened from a wax-sealed envelope.

Built as a client project in December 2026. No backend, no build step, no sign-up: one HTML file plus image assets.

**Live demo:** https://naenalie.github.io/christmas-postcard-maker/

![Kartu Pos Natal: card preview on the left, controls on the right](docs/screenshot.jpg)

> Antarmuka situs memakai Bahasa Indonesia. / The site's interface is in Indonesian.

## Features

- **Four card styles:** vintage postcard, lined double page, tall polka-dot card, and a four-photo photobooth strip.
- **Photos in stamp frames:** upload, drag to pan, and zoom each photo inside its frame. The photobooth strip can take photos straight from the camera.
- **Photo filters, all computed on canvas:** old film, sepia, black and white, pencil sketch, watercolour crayon, and cartoon.
- **Message and names:** title, message, "to" and "from" fields, several handwritten fonts, and title effects. Text is auto-fitted to the card.
- **Stickers and backgrounds:** cross-stitch stickers, ribbons, Christmas trees, gifts, and wreaths that can be dragged, resized, and deleted; pine, pink, linen, and polka-dot backgrounds.
- **Recipient view:** the card opens from an animated envelope with a wax seal, the way the recipient would see it.
- **Export:**
  - PNG of the card (with the Web Share API on phones that support it).
  - 9:16 MP4 video for Instagram or WhatsApp stories: envelope opening, falling snow, and a music-box "Silent Night". Frames are rendered one by one with WebCodecs and muxed into MP4, so the video stays smooth even on slower devices.
- **Snow you can sweep:** falling, settling snow on the page that the visitor can brush away, with a toggle for reduced motion.
- **Remembers your card:** the current design is kept in `localStorage`, so a refresh doesn't lose work.
- **Responsive:** the card sits on the left (sticky while scrolling) and the controls on the right on desktop; card first, then controls on phones.

## Tech

- Plain HTML, CSS, and JavaScript, with no framework or bundler.
- Canvas 2D for rendering the card, filters, the envelope scene, and the snow.
- WebCodecs (`VideoEncoder`, `AudioEncoder`) with [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) (MIT, bundled inline) for video export.
- Web Audio API for the music-box tune.
- `getUserMedia` for the photobooth camera (needs HTTPS or localhost).
- Google Fonts: Caprasimo, Figtree, Homemade Apple, Caveat, Dancing Script.

## Project structure

```
index.html            the whole app (markup, styles, scripts)
assets/backgrounds/   card and page backgrounds (JPEG)
assets/stickers/      sticker images (WebP)
assets/frames/        photo frame images (WebP)
```

## Run it locally

The page loads its images from `assets/`, and browsers block canvas export for pages opened straight from the file system. Serve the folder with any static server:

```bash
git clone https://github.com/naenalie/christmas-postcard-maker.git
cd christmas-postcard-maker
python3 -m http.server 8000
# open http://localhost:8000
```

Video export needs a browser with WebCodecs (recent Chrome, Edge, or Safari). Where the audio encoder isn't available, the video is saved without music.

## Deploy

It's a static site. This repo is published with GitHub Pages from the `main` branch root; any static host (Netlify, Vercel, Cloudflare Pages, or the client's own domain) works the same way by uploading the folder.

## Credits

- Cross-stitch sticker elements by @olga-cherniak, as credited in the site's footer.
- Interface writing and design process adapted from [unslop](https://github.com/heydamir) by Damir Sokolovsky (@heydamir), CC BY 4.0.
- [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) by Vanilagy, MIT License.
