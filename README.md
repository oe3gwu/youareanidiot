# You Are An Idiot

A nostalgic recreation of the classic internet prank site **"You Are An Idiot!"** — the looping video, the catchy tune, and the popup chaos that made early web browsing unforgettable.

Originally popularized on sites like `youdontknowwhoiam.org` and `youareanidiot.org`, this project preserves that experience as a simple static website.

## Features

- Full-screen looping video (`youare.mp4`)
- Background music that starts on click (`youare.mp3`)
- Popup windows that multiply when you try to leave (`lol.html`)
- Bouncing popup window behavior (legacy browser APIs)
- Keyboard traps for common shortcuts (Ctrl, Alt, Delete, F4)

## Project Structure

```
youareanidiot/
├── index.html      # Main entry page
├── lol.html        # Popup window page
├── you.js          # Popup logic, audio, and prank behavior
├── styles.css      # Full-screen video styling
├── idiot.png       # Open Graph / preview image
├── youare.mp4      # Looping video
└── youare.mp3      # Background audio
```

## Getting Started

No build step required — this is a plain HTML/CSS/JS site.

### Option 1: Open locally

Open `index.html` in your browser.

> **Note:** Some features (popup spawning, window movement) rely on browser APIs that modern browsers restrict for security. For the full experience, use an older browser or serve the files over HTTP.

### Option 2: Local web server

```bash
# Python 3
python3 -m http.server 8080

# Node.js (npx)
npx serve .
```

Then visit `http://localhost:8080`.

## How It Works

1. **`index.html`** loads the video and hidden audio element.
2. **`you.js`** handles click-to-play audio, spawns popup windows on mouse-out, and moves popups across the screen.
3. **`lol.html`** is the content shown inside each popup — same video loop, audio on autoplay.

## Browser Compatibility

| Feature              | Modern browsers | Legacy browsers |
|----------------------|-----------------|-----------------|
| Video loop           | Yes             | Yes             |
| Audio on click       | Yes             | Yes             |
| Popup multiplication | Limited         | Full            |
| Window movement      | Blocked         | Supported       |

Modern browsers block `window.moveTo()`, `window.open()` spam, and autoplay audio without user interaction. The core video experience still works everywhere.

## Disclaimer

This project is intended for nostalgic and educational purposes. Do not use it to annoy or harm others without their consent.

## License

This project recreates a well-known internet meme. Use responsibly.
