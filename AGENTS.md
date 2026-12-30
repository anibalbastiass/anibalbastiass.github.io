# AGENTS.md — Maintenance Guide for `anibalbastiass.github.io`

This file gives AI coding agents and human maintainers the context, conventions, and guardrails needed to safely update and evolve **Aníbal Bastías Soto's** personal portfolio at **https://anibalbastiass.github.io/**.

---

## 1. Architecture & Deployment

- **Hosting:** GitHub Pages (`build_type: legacy`), built automatically on push/merge to `master` from root (`/`).
- **Stack:** Zero-build static site — single `index.html` using Tailwind CSS CDN, Google Fonts (`Space Grotesk`, `Inter`, `JetBrains Mono`), Material Symbols Outlined, and self-hosted local images.
- **No Node/Build Pipeline:** Do **not** add `package.json`, `package-lock.json`, `node_modules/`, or bundler configs unless explicitly migrating to a framework (e.g., Astro/Vite). Keeping it zero-build prevents legacy dependency drift and Dependabot noise.

### Repository Layout

```text
.
├── index.html           # Entire portfolio landing page + inline dynamic tenure script
├── favicon.ico          # Site favicon
├── images/
│   ├── profile.jpg      # Portrait photo (Hero identity card)
│   ├── usm_logo.jpg     # UTFSM university logo (Education section)
│   └── logos/           # Self-hosted PNG company logos (Career Timeline)
│       ├── gamechanger.png
│       ├── enhanceit.png
│       ├── cardflight.png
│       ├── sweatworks.png
│       ├── mobdev.png
│       ├── scotiabank.png
│       ├── carsales.png
│       └── altavoz.png
├── AGENTS.md            # This maintenance guide
├── README.md            # Repository overview
└── LICENSE.md
```

---

## 2. Design System ("Dark Tactile Engineering")

Defined in the inline `tailwind.config` inside `<head>` of `index.html`:

| Token | Value | Usage |
| :--- | :--- | :--- |
| `obsidian` | `#0B0E14` | Primary page canvas & dark tile surfaces |
| `carbon` | `#131822` | Primary cards & containers |
| `carbon-elevated` | `#1A2130` | Nested cards, pills, and sub-panels |
| `hairline` | `#252E40` | 1px borders and subtle 48px background grid (`.bg-grid-tactile`) |
| `ink-primary` | `#F1F5F9` | Headings and primary text |
| `ink-secondary` | `#94A3B8` | Body copy and metadata |
| `blue-signal` | `#60A5FA` | Primary CTAs, links, section eyebrows |
| `blue-soft` | `#DBEAFE` | CTA hover state |
| `cobalt-deep` | `#101D36` | Closing Media & Contact spread background |
| `android-mint` | `#3DDC84` | Status dots, Android/KMP accents, current tenure badge |

- **Typography:** `font-display` (`Space Grotesk`), `font-sans` (`Inter`), `font-mono` (`JetBrains Mono`).
- **Design Origin:** Originally explored in Google Stitch (*Option A: Dark Tactile Engineering*, blended with *Option B*'s closing contact spread), then refined for production.

---

## 3. Asset & Image Rules

1. **Always self-host raster assets** under `images/` or `images/logos/`.
2. **Never reference temporary or auth-gated external URLs** (especially Google Stitch `lh3.googleusercontent.com/aida/...` links, which redirect unauthenticated visitors to Google Sign-In).
3. **Institution & Brand Icons:**
   - Company logos in `#career` live in `images/logos/*.png` (match container background to logo contrast: `bg-obsidian` for dark icons like GameChanger/SweatWorks, `bg-white` for transparent/light icons, brand tint for solid-color marks like Scotiabank/carsales).
   - Course/certification badges in `#credentials` use inline SVGs or Material Symbols so they never break.
4. **Flagship Project Previews:** Use self-hosted WebP images under `images/flagships/`. Distinguish app screenshots from documentation previews and link each image to its full-size version.

---

## 4. Dynamic Counters (`index.html` Inline Script)

At the bottom of `index.html`, a small zero-dependency `<script>` keeps time-sensitive numbers accurate automatically:

- **`#gc-tenure` (Current Job Tenure):** Computes inclusive months since **May 2022** (`(now.getFullYear() - 2022) * 12 + (now.getMonth() - 4) + 1`), matching LinkedIn's tenure format (`Current · X yrs Y mos`).
  - *If Aníbal changes roles:* Update the start year/month constants in the script, update the static fallback text inside `#gc-tenure`, and move GameChanger to the Prior Roles grid with fixed dates.
- **`.exp-years` (Total Experience):** Computes `Math.max(12, now.getFullYear() - 2014)` and updates all three occurrences (Hero bio, Identity card stat, and Career Timeline eyebrow). Static `12` remains in HTML as a no-JS fallback.

---

## 5. Canonical Links (Do Not Break)

- **Portfolio:** `https://anibalbastiass.github.io/`
- **GitHub:** `https://github.com/anibalbastiass`
- **LinkedIn:** `https://www.linkedin.com/in/anibalbastias`
- **Medium:** `https://anibalbastias.medium.com/` *(note: use the custom subdomain, not `medium.com/@anibalbastiass`)*
- **YouTube:** `https://www.youtube.com/@anibalbastiass`
- **X:** `https://x.com/anibal_bastias`
- **Email:** `anibal.bastias@gmail.com`
- **Flagship Portals:**
  - ABS Leaf Recognition: `https://abs-leaf-recognition.web.app/`
  - ABS Smart Home: `https://anibalbastiass.github.io/abs-home-manager/`
  - ABS Cart Linker: `https://anibalbastiass.github.io/abs-thermomix-linker/`

---

## 6. Common Update Workflows

### Adding a New Role or Company
1. Save a square PNG logo (64–128px) to `images/logos/<company>.png`.
2. Add or update the card in `#career` in `index.html`.
3. Update the Hero badge/bio if the current company or focus changes.

### Adding a New Flagship Project
1. Add a new `<article>` card inside `#flagships` with a live showcase link, stack badges, and either a self-hosted image in `images/` or a matching Tailwind UI preview header.

### Adding Courses or Certifications
1. Add a new `<li>` inside the **Courses & Certifications** card in `#credentials` with a crisp 32×32 (`w-8 h-8`) institution logo badge.

### Testing & Publishing
1. Preview locally: `python3 -m http.server 8000` and inspect desktop & mobile layouts at `http://localhost:8000`.
2. Open a Pull Request into `master` (prefer squash-merge and delete the feature branch).
3. Verify the `pages-build-deployment` workflow succeeds in GitHub Actions before closing out.
