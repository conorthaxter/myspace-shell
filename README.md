# myspace-profile-template

A free, single-file MySpace-style profile page you can customize and host yourself. No coding experience needed yayyyyy :) 

**[Live preview →](https://conorthaxter.github.io/myspace-shell/)**

---

## What's included

- `index.html` — the whole page (layout, styles, and instructions all in one file)
- `onlinenow.gif` — the classic "online now" gif, included and ready to use

---

## How to use it

### Step 1 — Get the files

Click the green **Code** button on this page → **Download ZIP**, then unzip it somewhere on your computer.

Or if you're comfortable with git: `git clone https://github.com/conorthaxter/myspace-shell.git`

### Step 2 — Edit it

Open `index.html` in any text editor:
- **Notepad** (Windows)
- **TextEdit** (Mac — make sure it's in plain text mode: Format → Make Plain Text)
- **VS Code** (free download at code.visualstudio.com — recommended bc you can live preview)

Search for **`INSERT YOURS`** — every single thing you need to change is marked with that. Replace each one with your own info. Instructions are written right next to each spot in the code.

### Step 3 — Preview it

Save the file, then double-click `index.html` to open it in your browser. It works locally — no internet connection needed to preview.

> Note: your profile photo and any images you add won't show up until they're in the same folder as the HTML file.

### Step 4 — Put it online (free)

**Option A — GitHub Pages (recommended)**
1. Create a free account at [github.com](https://github.com)
2. Click **+** → **New repository**, name it anything, set it to Public
3. Upload `index.html` and `onlinenow.gif` (and any images you're using)
4. Go to **Settings → Pages**, set source to **main / (root)**, click Save
5. Your page will be live at `https://YOURUSERNAME.github.io/REPONAME/`

**Option B — Neocities (recommended if you want to be a little nasty and have some fun)**
1. Create a free account at [neocities.org](https://neocities.org)
2. Drag and drop `index.html` + `onlinenow.gif` into your dashboard
3. Live immediately at `https://YOURUSERNAME.neocities.org`

---

## Customization tips

- **Change the color scheme:** Edit the color values at the top of the `<style>` block. Every color on the page is controlled from one place.
- **Add a tiled background:** In the CSS, replace `background: var(--page-bg)` with `background-image: url('your-bg.gif'); background-repeat: repeat;`
- **Add more links:** In the "Contacting" section, copy any `<a href="...">Label</a>` line and fill in your URL.
- **Top 8 can be anything:** Friends, albums, movies, books — each slot just needs an image and a link.
- **Add a music player:** Spotify, Bandcamp, and SoundCloud all have embed codes you can paste in. Instructions are in the HTML.
- **Add a blog section:** It's included but hidden by default. Instructions for turning it on (including auto-loading from an RSS feed) are in the HTML.

---

Made by [Conor Thaxter](https://conor.bio)
