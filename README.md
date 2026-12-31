# Lumora — Rocket a 2027 Wish 🚀✨

An interactive 3D Earth web experience where you write a New Year 2027 wish on a tactile sheet of paper, launch a 3D paper rocket across the globe, watch it crash onto real satellite imagery with fireworks, and share a self-contained link with friends — **no backend or database required**.

## Features

- **Interactive 3D Earth** — Drag to spin, scroll/pinch to zoom, switch between 4 globe skins (**Night**, **Day**, **Marble**, **Noir**), pause/resume rotation, and tap the sky for fireworks sparks.
- **6 Orbiting 3D Satellites** — Inclined orbital paths with metallic buses, solar array wings, dish antennas, and blinking beacon LEDs built with Three.js. Click any satellite for a radio ping and live telemetry badge.
- **Physical Paper Composer** — Hidden on load so the globe stays front-and-center. Click **Write a Wish** to unfold a standalone paper sheet (no heavy modal box) with:
  - **3 Paper Styles:** Ruled Notebook, Airmail, and Vintage Parchment
  - **4 Fountain Ink Colors:** Blue, Charcoal, Crimson, and Forest Green
  - **Interactive Postage Stamps:** Personalized with your origin city and drop animation
  - **🎲 Cute Wish Dice Generator:** 16 built-in loving/cute 2027 wish templates with a roll animation
  - **Optional Phone Number:** Enter a 10–15 digit number for direct WhatsApp/SMS chat, or leave blank to pick a contact / copy the link
  - **Inline Target Picker:** Tap Earth anywhere to lock a crash spot, or hit **Surprise City**
- **Orbital Rocket Launch & Satellite Crash** — Real great-circle 3D rocket flight with live telemetry (`Altitude`, `Distance`, `Stage`), smooth transition into Esri World Imagery satellite maps via Leaflet, dive impact, screen shake, shockwave rings, and celebration fireworks.
- **Soothing Ambient Soundtrack & SFX** — Pure Web Audio synthesizer with breathing pad chords (`Fmaj7 → Em7 → Dm7 → Cmaj7 → Am7 → G6`), soft kalimba/music-box melody, cosmic breeze, convolution reverb, animated equalizer toggle, and tactile UI/rocket sound effects.
- **Zero-Backend Shareable Links** — Encodes the entire wish (message, route, paper style, ink color, and stamp) directly into the URL hash (`#...`) with safe UTF-8 base64url encoding and padding. Receivers unlock the rocket tracking replay and see the exact letter you designed.
- **Preview & Accessible UX** — Built-in **Preview Wish** button to test the receiver flow immediately, native `<dialog>` top-layer animations with reduced-motion support, `Esc`/outside-click dismiss, and after-interaction form validation.

## Project Structure

```text
WishVerse2027/
├── index.html   # Root entry copy for deployment (GitHub Pages / Vercel / Netlify)
├── lumora.html     # Source standalone app
└── README.md    # Documentation & deployment guide
```

> Everything lives in a single self-contained HTML file (no build step, no `npm install`).

## Run Locally

Open `index.html` (or `hmm.html`) directly in your browser, or run a quick local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

> **Note:** Shareable wish links use the URL currently in your address bar. Links created from `file://` or `localhost` / `127.0.0.1` only work on your device — deploy online so friends can open them on WhatsApp, SMS, or any phone.

## Deploy Online (Free)

### Option 1: Vercel CLI (fast)
```bash
cd "/Users/rathodumesh/Desktop/VS CODE/WishVerse2027"
vercel login
vercel --prod
```

### Option 2: Netlify Drop (no CLI)
1. Go to https://app.netlify.com/drop
2. Drag the `WishVerse2027` folder (containing `index.html`) into the browser.
3. Share wishes generated from your live `https://...netlify.app` link.

### Option 3: GitHub Pages
1. Push this folder to a public GitHub repository.
2. Go to **Settings → Pages**.
3. Set **Source** to **Deploy from a branch** → `main` / `/ (root)` and click **Save**.

## Tech Stack

- **Three.js `0.160.0`** — 3D rocket, satellites, orbital rings, raycasting & lighting
- **Globe.gl `2.32.4`** — Interactive 3D Earth, arcs, atmosphere, downlink rings & markers
- **Leaflet `1.9.4` + Esri World Imagery** — High-zoom satellite map landing sequence
- **Web Audio API** — Procedural soothing ambient soundtrack & sound effects
- **Google Fonts** — `Fraunces`, `Caveat`, `Courier Prime`, and `Inter`

## Browser Notes

- Audio starts smoothly after your first click/tap (browser autoplay policy).
- Geolocation is optional — if declined or unavailable, origin defaults to New Delhi.
- Works on modern desktop and mobile browsers (Chrome, Edge, Firefox, Safari).

## License

MIT — feel free to customize and send wishes into 2027!

## Dev
Made With love by Rathod Umesh
