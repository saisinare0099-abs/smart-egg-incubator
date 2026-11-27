# Smart Egg Incubator — Engineering Journal

**Team No. 12** · **Sanjivani University** · **Academic Year 2026–2027**  
**Project Guide:** Dr. Kiran Wakchaure  
**Program:** Makerspace Engineering Project

---

## Project Overview

This repository hosts the static engineering documentation website for the **Smart Egg Incubator** prototype.

- **Controller:** Arduino Nano
- **Sensing:** DHT22 temperature and relative humidity sensor
- **Heating Control:** Relay module switching two 60 W bulbs (120 W total nominal heating load) based on programmed temperature thresholds (`<= 36.5 °C` ON, hysteresis hold between thresholds, `>= 37.5 °C` OFF)
- **Peripherals:** 16×2 I2C LCD display, circulation fan, and buzzer
- **Manual Operations:** Egg turning and humidity management (water tray) are currently performed manually
- **Capacity & Trial Scope:** 20-egg reported tray capacity; 6 eggs in reported trial; reported enclosure footprint ~45 × 45 cm (subject to confirmation)

---

## Folder Structure

```text
smart-egg-incubator/
├── index.html                        # Main single-page engineering journal (edit text & links here)
├── .nojekyll                          # Ensures GitHub Pages serves static files cleanly
├── README.md                         # Setup, editing, and GitHub Pages deployment guide
├── css/
│   └── styles.css                    # Responsive styling, navy/teal theme, tables & modals
├── js/
│   └── main.js                       # Navigation, interactive flowchart, filters, lightbox & code copy
├── images/                           # Replace .svg placeholders with your real .jpg / .png photos
│   ├── hero-prototype.svg
│   ├── journey-01-idea.svg ... journey-10-final.svg
│   ├── cad-*.svg, mech-*.svg
│   ├── electronics-wiring-diagram.svg, electronics-hardware-setup.svg
│   ├── gallery-*.svg
│   └── team-guide.svg, team-member-1.svg ... team-member-4.svg
├── code/
│   └── smart_egg_incubator_placeholder.ino   # Replace with your verified final Arduino Nano sketch
├── docs/                             # Place Project Report PDF and Project Poster PDF here
└── cad/                              # Place CAD files (.step, .stl, .dwg, .zip) here
```

---

## How to Run Locally

Because this site uses pure HTML, CSS, and JavaScript with no build step required, you can preview it immediately:

### Option 1: Open directly in a browser
1. Open the `smart-egg-incubator` folder.
2. Double-click `index.html` to open it in Chrome, Edge, or Firefox.

### Option 2: Run a local HTTP server (recommended)
If you have Python or VS Code installed:

- **Using VS Code:** Install the *Live Server* extension, right-click `index.html`, and select **Open with Live Server**.
- **Using Python:**
  ```bash
  cd smart-egg-incubator
  python -m http.server 8000
  ```
  Then open `http://localhost:8000` in your browser.

---

## How to Replace Placeholders With Your Real Data

1. **Images (`images/`):**
   - Save your real `.jpg` or `.png` photos inside the `images/` folder (for example, `images/hero-prototype.jpg`).
   - Open `index.html`, search for the matching `.svg` filename (for example, `images/hero-prototype.svg`), and change it to `images/hero-prototype.jpg`.
   - Keep filenames lowercase without spaces (use hyphens like `gallery-wiring.jpg`) so links never break on GitHub Pages.

2. **Team Names, Dates & Test Logs (`index.html`):**
   - Search `index.html` for `TBD` or `[Placeholder` to fill in:
     - Team Member 1–4 names, roll numbers, and responsibilities (`#team`)
     - Project Journey dates and notes (`#project-journey`)
     - Verified enclosure dimensions and materials (`#mechanical-design`)
     - Component specifications in the Component Register (`#components`)
     - Experimental test readings in the Verification Test Log (`#testing-results`)

3. **Arduino Code (`index.html` & `code/`):**
   - Save your final verified `.ino` file inside `code/` (e.g., `code/smart_egg_incubator.ino`).
   - Update the download link in `#documentation-resources` inside `index.html`.
   - Paste the same verified code inside `<code id="arduinoCodeBlock">` in `index.html`, and fill in the four explanation cards (`Sensor Reading Logic`, `Relay Control Logic`, `LCD Display Logic`, `Buzzer Logic`) plus the `Buzzer` and `Invalid Sensor Reading` notes in `#electronics-control`.

4. **PDFs, CAD Files & Video (`docs/`, `cad/`, `index.html`):**
   - Copy your Project Report PDF and Poster into `docs/` and CAD archive into `cad/`.
   - In `#documentation-resources` inside `index.html`, update each `href="#..."` to point to the file path (for example `href="docs/Smart-Egg-Incubator-Report.pdf"`) or your video URL (`https://youtu.be/...`), and remove `data-placeholder-link`.

---

## How to Upload to GitHub & Enable GitHub Pages

1. **Create a GitHub Repository:**
   - Sign in to [GitHub](https://github.com) as **`saisinare0099-abs`** and click **New repository**.
   - Name it `smart-egg-incubator`, set it to **Public**, and click **Create repository**.

2. **Upload Project Files (Web Browser Method — Easiest for Beginners):**
   - On the new repository page, click **uploading an existing file**.
   - Drag and drop everything *inside* `smart-egg-incubator/` (`index.html`, `.nojekyll`, `README.md`, `css/`, `js/`, `images/`, `video/`, `code/`, `docs/`, `cad/`).
   - Add a commit message such as `Initial commit: Smart Egg Incubator engineering journal` and click **Commit changes**.

   *(Alternative Git CLI method:)*
   ```bash
   cd smart-egg-incubator
   git init
   git add .
   git commit -m "Initial commit: Smart Egg Incubator engineering journal"
   git branch -M main
   git remote add origin https://github.com/saisinare0099-abs/smart-egg-incubator.git
   git push -u origin main
   ```

3. **Enable GitHub Pages:**
   - Open your repository on GitHub and go to **Settings** → **Pages**.
   - Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
   - Under **Branch**, select **`main`** and folder **`/ (root)`**, then click **Save**.
   - Wait 1–2 minutes and refresh the **Pages** settings screen. Your live site URL will appear at:
     `https://saisinare0099-abs.github.io/smart-egg-incubator/`
