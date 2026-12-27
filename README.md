# Font Awesome 7.3.1 — Offline Icon Browser & Quick Setup Kit

A standalone **100% offline** Font Awesome `7.3.1` icon browser (`1,992` free icons) and ready-to-paste starter kit (**Jahid Hossen / Pioneer Technical Training Academy**).

---

## Setup in 2 Simple Steps

### Step 1: Extract & Paste into Your Project
1. Download ZIP (**Code -> Download ZIP**) and **Right-click -> Extract All** (or `git clone https://github.com/JahidGittu/font-awesome-offline-kit.git`).
2. Copy `My-Project/assets/fontawesome/` into your project's `assets/` folder (or start coding directly inside `My-Project/`). Keep `css/` and `webfonts/` inside the same `fontawesome/` folder.

```text
Your-Project/
├── index.html
└── assets/fontawesome/   (css/ + webfonts/)
```

### Step 2: Copy `<link>` into HTML `<head>`
```html
<link rel="stylesheet" href="./assets/fontawesome/css/all.min.css">
```

Then open [`font-awesome-offline-guide.html`](./font-awesome-offline-guide.html) in Chrome/Edge, search any of the `1,992` icons offline, copy its `<i class="..."></i>` tag, and paste it in your HTML `<body>`:

```html
<i class="fa-solid fa-house"></i>
<i class="fa-regular fa-user"></i>
<i class="fa-brands fa-github"></i>
```

> [!TIP]
> **Local Practice vs. Live Deploy:** Keep `./assets/fontawesome/` inside your project and it works everywhere (offline, VS Code Live Server, and GitHub Pages). If you reuse one central `../fontawesome/` folder for daily practice, swap the `<head>` link to the **Live CDN** before publishing online:
> ```html
> <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.3.1/css/all.min.css">
> ```

---

## What's Inside

- [`font-awesome-offline-guide.html`](./font-awesome-offline-guide.html) — Self-contained `1,992`-icon offline search (`Popular` essentials, `68` topic packs, live preview modal, 1-click HTML/JSX/CSS copy, and 2-Step Setup tab).
- [`My-Project/`](./My-Project/index.html) — Clean starter HTML folder with `assets/fontawesome/` (`css/` + `webfonts/`) ready for VS Code.
- [`README.txt`](./README.txt) — Quick 2-step offline cheat sheet (English & Bangla).

## বাংলা ২-ধাপের গাইড
১. ZIP ফাইল **Extract All** করে `My-Project/assets/fontawesome/` ফোল্ডারটি নিজের প্রজেক্টের `assets/`-এ পেস্ট করুন (অথবা সরাসরি `My-Project/` ব্যবহার করুন)।  
২. HTML `<head>`-এ `<link rel="stylesheet" href="./assets/fontawesome/css/all.min.css">` বসিয়ে `font-awesome-offline-guide.html` থেকে আইকন কপি করে পেস্ট করুন।

## License
Font Awesome Free `7.3.1` (Icons: CC BY 4.0, Fonts: SIL OFL 1.1, Code: MIT). See [`My-Project/assets/fontawesome/LICENSE.txt`](./My-Project/assets/fontawesome/LICENSE.txt).
