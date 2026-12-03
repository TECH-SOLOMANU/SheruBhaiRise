# Sheru Bhai: Jungle Rise

A deploy-ready, 60 FPS 2D top-down open-world action RPG built with **HTML5 + Phaser 3 (CDN)** and plain JavaScript—no build step required. Playable on both desktop keyboards and mobile touchscreens (virtual joystick + action buttons).

---

## Folder Structure

```text
sheru-bhai-jungle-rise/
├── index.html        # Main menu, Story, How to Play, Share button, Top & Bottom AdSense units
├── game.html         # Full-screen Phaser 3 game, HUD, mini-map, dialogs, Game Over + AdSense unit
├── about.html        # Lore, world zones, and campaign overview
├── privacy.html      # Privacy Policy covering localStorage saves, cookies, and Google AdSense
├── contact.html      # Accessible contact form
├── ads.txt           # AdSense publisher verification file
├── css/
│   ├── styles.css    # Shared responsive layout & theme tokens
│   └── game.css      # Game HUD, virtual joystick, dialogs, and Game Over screen
├── js/
│   ├── assets.js     # Single config file for placeholder colors/shapes & custom sprite URLs
│   ├── sound.js      # Procedural Web Audio API sound manager with mute toggle
│   ├── save.js       # localStorage autosave manager
│   ├── missions.js   # Story chapters, 5 missions, upgrades, and world coordinates
│   ├── controls.js   # Desktop keyboard + mobile virtual joystick & buttons
│   ├── entities.js   # Texture loader/generator, enemy AI (patrol/chase/attack), health bars
│   ├── game.js       # Phaser 3 JungleScene, combat, dragon mount, mini-map, UI orchestration
│   └── site.js       # Menu save hydration, Web Share / clipboard button, contact form handler
└── assets/
    ├── og-cover.svg  # Open Graph social preview cover & favicon
    └── README-assets.txt
```

---

## 1. How to Run Locally

Because browsers enforce standard HTTP semantics for features like `localStorage` and clean routing, serve the folder with any static HTTP server:

**Option A — Node.js (`serve`):**
```bash
npx serve .
```

**Option B — Python 3:**
```bash
python -m http.server 8080
```

**Option C — VS Code Live Server:**
Open the project folder in VS Code and click **Go Live** on `index.html`.

Then visit `http://localhost:8080` (or the port printed by your server) in Chrome, Edge, Firefox, or on your phone over your local network.

---

## 2. How to Add Custom Sprites

All visual placeholders and sprite paths live in one config file: **`js/assets.js`**.

1. Drop your transparent PNG/WebP sprite files into the `assets/` folder (for example, `assets/sheru.png`, `assets/amma.png`, `assets/vikram.png`, `assets/dragon.png`).
2. Open `js/assets.js` and replace `spriteUrl: null` with your image path for any entity:
   ```js
   sheru: {
     key: "sprite_sheru",
     spriteUrl: "assets/sheru.png", // Swaps out the colored placeholder shape!
     frameWidth: 64,
     frameHeight: 64,
     scale: 1,
     ...
   }
   ```
3. Recommended image dimensions:
   - **Sheru, Amma, Meera, Gang Lions:** `64×64` px
   - **Cub (Leo):** `48×48` px
   - **Raghav (Mid-boss):** `80×80` px
   - **Vikram (Final Boss) & Sky Dragon:** `96×96` px
   - **Meat & Gem pickups:** `36×36` px

If `spriteUrl` is `null`, the game automatically renders the configured colored vector shapes from `js/assets.js`.

---

## 3. How to Put In Your AdSense Ad Slot IDs

Your Google AdSense script (`ca-pub-3565928503823449`) and `ads.txt` are already configured in every HTML page.

To connect your live AdSense units:
1. In your Google AdSense dashboard, create **3 responsive Display ad units** (e.g., *Menu Top*, *Menu Bottom*, and *Game Over*).
2. Replace the placeholder `data-ad-slot` values:
   - **`index.html`** (Top Banner): replace `data-ad-slot="REPLACE_ME_TOP_BANNER"` with your numeric slot ID.
   - **`index.html`** (Bottom Banner): replace `data-ad-slot="REPLACE_ME_BOTTOM_BANNER"` with your numeric slot ID.
   - **`game.html`** (Game Over Screen): replace `data-ad-slot="REPLACE_ME_GAMEOVER"` with your numeric slot ID.
3. **Optional Rewarded Ad Hook:** In `js/game.js`, look for `dom.btnWatchAd.addEventListener("click", ...)` to replace the 3-second placeholder timer with Google H5 Games Ad Placement (`adBreak`) when approved.

> **Ad Policy Compliance:** Gameplay ads are never placed over the canvas or touch controls. The Game Over ad container is strictly separated below the Game Over card while the active game stage is hidden.

---

## 4. How to Deploy to Netlify or Vercel

Since there is no build step, deployment takes under a minute.

### Deploy to Netlify
- **Drag & Drop:** Go to [app.netlify.com](https://app.netlify.com/), click **Add new site → Deploy manually**, and drag the entire `sheru-bhai-jungle-rise` folder into the upload box.
- **CLI:**
  ```bash
  npm i -g netlify-cli
  netlify deploy --prod --dir .
  ```
- **Verify `ads.txt`:** After deploying, confirm `https://your-domain.com/ads.txt` returns:
  `google.com, pub-3565928503823449, DIRECT, f08c47fec0942fa0`

### Deploy to Vercel
- **CLI:**
  ```bash
  npm i -g vercel
  vercel --prod
  ```
  When prompted for build settings, accept the defaults (**No build command**, **Output directory: `.`**).
- **Git Integration:** Push the folder to GitHub/GitLab, import the repository in [vercel.com](https://vercel.com/), set **Framework Preset** to **Other**, and click **Deploy**.

### Open Graph Preview Tip
For rich WhatsApp & Instagram link previews, update `og:image` in `index.html` to a full `https://` URL (and optionally export `assets/og-cover.svg` as a `1200×630` PNG, since WhatsApp prefers PNG/JPG for link preview thumbnails).

