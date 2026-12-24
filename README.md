# Herdingnomad Studios — BonBon Stylesheets

A collection of custom, Chromium 108-safe CSS stylesheets for the **[BonBon](https://github.com/scripting/BonBon)** Markdown web browser.

Unlike BonBon's default themes, every stylesheet in this pack intentionally restyles BonBon's image containers (`.divPage .divInlineImage` for captioned photos, `.divPage .pImageOnly` for uncaptioned photos, and `.divPage img.imgRightMargin` for right-floated lead images) while keeping BonBon's browser chrome completely untouched.

---

## Included Stylesheets

| Stylesheet | Vibe | Light / Dark | Network / Fonts |
| :--- | :--- | :--- | :--- |
| **[`HNS-Scrapbook.css`](./HNS-Scrapbook.css)** | Warm cardstock scrapbook with 3D beveled taped Polaroid prints and die-cut margin stickers | Light mode only | Loads Google Font `Caveat` for Polaroid captions (offline fallback: `Segoe Print` / `Bradley Hand` / `Georgia`) |
| **[`HNS-FieldNotes.css`](./HNS-FieldNotes.css)** | Quiet literary & archival journal in forest green, antique gold, and matted photo plates | Automatic Light & Dark | 100% offline (uses BonBon's bundled `EB Garamond`) |
| **[`HNS-Magazine.css`](./HNS-Magazine.css)** | High-contrast print feature layout with crimson (`#ac0202`) drop caps, pull quotes, and borderless photos | Automatic Light & Dark | 100% offline (uses BonBon's bundled `Libre Franklin` + system serifs) |

---

## Previews

### `HNS-Scrapbook.css`

Warm scrapbook cardstock texture, 3D beveled Polaroid frames with translucent masking tape, handwritten captions, and die-cut white-bordered margin stickers. Respects `prefers-reduced-motion: reduce`.

> *Privacy / offline note:* Loads `Caveat` from Google Fonts for Polaroid captions and degrades gracefully to local cursive/serif fonts if offline or blocked.

| Header & Die-Cut Margin Sticker | Taped Polaroid & Blockquote |
| :---: | :---: |
| ![HNS-Scrapbook header and margin sticker](./screenshots/hns-scrapbook-header.png) | ![HNS-Scrapbook taped Polaroid and blockquote](./screenshots/hns-scrapbook-polaroid.png) |

---

### `HNS-FieldNotes.css`

100% offline archival journal using BonBon's bundled **EB Garamond**, small-caps extending date lines, double-hairline gold rules, and softly matted photo plates. Automatically adapts to your OS light or dark mode.

| Header & Matted Inset Photo | Double-Hairline Rule, Quote & Lists |
| :---: | :---: |
| ![HNS-FieldNotes header and inset photo](./screenshots/hns-fieldnotes-header.png) | ![HNS-FieldNotes blockquote and lists](./screenshots/hns-fieldnotes-quotes.png) |

---

### `HNS-Magazine.css`

100% offline print-feature layout with a bold masthead rule, crimson (`#ac0202`) drop cap, centered italic pull quotes, BonBon's bundled **Libre Franklin** kickers/captions, and clean borderless photos. Automatically adapts to your OS light or dark mode.

| Masthead, Drop Cap & Inset Photo | Pull Quote & Lists |
| :---: | :---: |
| ![HNS-Magazine masthead and drop cap](./screenshots/hns-magazine-header.png) | ![HNS-Magazine pull quote and lists](./screenshots/hns-magazine-quotes.png) |

---

## How to Install in BonBon

1. Download any `.css` file you want from this repository (`HNS-Scrapbook.css`, `HNS-FieldNotes.css`, or `HNS-Magazine.css`).
2. In BonBon, open your data folder:
   - Click the **`⋮` (More)** menu → **Data folder** (or **File** → **Open Data Folder**).
   - Open the **`stylesheets`** folder inside it.
     - *Windows default:* `%APPDATA%\BonBon\stylesheets\`
3. Copy the `.css` file(s) into the `stylesheets` folder.
4. Click the **`A`** (Stylesheets) button in BonBon's address bar and choose **`HNS-Scrapbook`**, **`HNS-FieldNotes`**, or **`HNS-Magazine`**.

> **Tip when editing stylesheets:** If you modify a `.css` file that is already active in BonBon, click the **Reload** button in BonBon's toolbar so it re-reads the updated file from disk.

---

## Technical Notes

- **Chromium 108-safe:** Avoids newer CSS features (`color-mix()`, `text-wrap: balance`) so everything renders reliably in BonBon's Electron/Chromium 108 engine.
- **Chrome-safe scoping:** Image and link rules are scoped under `.divPage` so BonBon's tab bar, address bar, bookmarks bar favicons, and standalone image viewer are unaffected.
