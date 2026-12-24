# AVIF to JPG

AVIF images downloaded from modern websites become JPG files that open in any app. Batch conversion with a live quality preview, done entirely in your browser.

**[Try the live online demo](https://xnian.app/files/avif-to-jpg/?utm_source=github&utm_medium=referral&utm_campaign=avif_to_jpg)**

## Run locally

Download this repository, extract it, and serve its directory with Python 3.

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/. Keep all repository files together. The application is ready to use without a build step. A current browser is required. Camera and microphone tools require browser permission and a secure origin such as localhost or HTTPS. Video features depend on browser codec support and available memory.

## Source

- index.html contains the English interface.
- app.js contains the readable application logic and bundled dependencies.
- styles.css contains the responsive styling.

## Privacy

Files are processed on your device. The standalone tool contains no analytics or upload endpoint. Demo links open XNian Studio with GitHub referral parameters.

## How to convert AVIF to JPG

1. **Add your AVIF images.** Drop them on the page or click to choose them. You can mix in as many as you like.
2. **Check the preview.** Drag the line across the picture to compare the original with the converted copy. Move the quality slider if the file should be smaller or look better.
3. **Download the JPG files.** One image downloads on its own. Several arrive together in a ZIP file.

## Frequently asked questions

### What is an AVIF file?

AVIF is a modern image format that websites use because it makes small, high-quality files. It is common on social networks and image platforms. Current browsers display it, but many older programs, phones, and printers cannot open it.

### Why does an AVIF image open in my browser but not in my photo app?

Browsers learned to read AVIF first. Photo viewers, office programs, and older operating systems often lag years behind. Converting to JPG makes the picture work everywhere.

### Does AVIF to JPG lower the quality?

A little. JPG is a lossy format, so a small amount of detail is lost. At quality 90 the difference is hard to see. Zoom the preview to 100% or 200% to check fine detail before you download.

### Can an animated AVIF be converted?

Only its first frame is saved as a still JPG. For animation, a video format such as WebM or MP4 is the better choice.

### Are my AVIF files uploaded?

No. The picture is decoded and saved by your own browser. Nothing is sent to a server.

## License

MIT © 2026 MZCretin. See [LICENSE](LICENSE). Bundled dependencies retain their licenses in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
