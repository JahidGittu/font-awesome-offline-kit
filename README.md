# Font Awesome 7.3.1 — Offline Icon Browser & Student Starter Kit

A complete, standalone **100% offline** Font Awesome `7.3.1` toolkit built for web development students and instructors (**Jahid Hossen / Pioneer Technical Training Academy**). Search icons without internet, preview styles cleanly, copy `<i class="..."></i>` snippets straight into VS Code, and wire local Font Awesome assets into any project.

---

## Features

- **1,992 Free Font Awesome 7.3.1 Icons Embedded Offline:**
  - `1,422` Solid + `169` Regular + `572` Brands icons (`fa-solid`, `fa-regular`, `fa-brands`).
  - Three `.woff2` webfonts and stylesheet definitions embedded right inside [`font-awesome-offline-guide.html`](./font-awesome-offline-guide.html) — works cleanly even over `file:///` with zero internet requests.
- **Font Awesome-Style Search, Popular Essentials & 68 Topic Packs:**
  - **Popular Tab:** `234` unique curated web essentials across `10` organized groups (`Navigation & Core UI`, `Arrows & Actions`, `Users & Scheduling`, `E-Commerce & Food`, `Media & Devices`, `Developer & Files`, `Popular Brands & Social`, `Animals & Nature`, `Weather, Space & Travel`, and `Currency, Health, Gaming & Fun`).
  - **Topic Packs (`68` Packs):** Visual pack cards with live 4-icon previews covering `Animals`, `Weather`, `Food + Beverage`, `Medical + Health`, `Education`, `Money` (including `bangladeshi-taka-sign`), `Gaming`, `Sports + Fitness`, `Travel + Hotel`, `Emoji`, `Science`, and more.
  - **Instant Search & Preview Modal:** Supports icon names, aliases (`home` -> `house`, `search` -> `magnifying-glass`, `close` -> `xmark`), pasted classes (`fa-solid fa-user`), and Unicode (`\f015`), with a `Dark` / `Light` preview stage, `fa-lg`..`fa-2x` sizing, built-in animations (`fa-beat`, `fa-bounce`, `fa-spin`, `fa-shake`), and 1-click copy for **HTML**, **CSS Class**, **React JSX**, or **CSS Content**.
- **Dynamic Setup Configurator (Tabbed):**
  - Separate **Icon Browser** and **Offline Setup Guide** workspace tabs.
  - Auto-detects the extracted folder path when opened locally via `file:///` and generates copyable setup commands plus `1-Line (all.min.css)` or `4-Line (Modular)` `<link>` snippets.
- **Ready VS Code Starter Project (`starter-project/`):**
  - Includes [`starter-project/index.html`](./starter-project/index.html) pre-wired to local CSS and `.woff2` files so students can test offline rendering immediately.

---

## Repository & Kit Structure

```text
FontAwesome-7.3.1-Offline-Kit/
├── font-awesome-offline-guide.html   # Standalone 1,992-icon offline search + setup guide
├── README.md                         # Full documentation & step-by-step setup (this file)
├── README.txt                        # Plain-text quick start for extracted ZIP users
└── starter-project/                  # Ready-to-run VS Code HTML template
    ├── index.html
    └── assets/
        └── fontawesome/
            ├── LICENSE.txt           # Font Awesome Free 7.3.1 license (CC BY 4.0 / SIL OFL / MIT)
            ├── css/
            │   ├── all.css / all.min.css
            │   ├── fontawesome.css / fontawesome.min.css
            │   ├── solid.css / solid.min.css
            │   ├── regular.css / regular.min.css
            │   └── brands.css / brands.min.css
            └── webfonts/
                ├── fa-brands-400.woff2
                ├── fa-regular-400.woff2
                ├── fa-solid-900.woff2
                └── fa-v4compatibility.woff2
```

---

## Quick Start (Download & Use Offline)

1. **Get the Kit:**
   - **Download ZIP:** Click **Code -> Download ZIP** on GitHub, then **Right-click -> Extract All** before opening files.
   - **Or Clone via Git:**
     ```bash
     git clone https://github.com/JahidGittu/font-awesome-offline-kit.git
     ```
2. **Search & Copy Icons (`font-awesome-offline-guide.html`):**
   - Double-click `font-awesome-offline-guide.html` in any browser (Chrome, Edge, Firefox).
   - Browse the **Popular** essentials, open **Topic Packs (68)** (like `Animals`), or press `/` (`Ctrl + K`) to search all `1,992` icons.
   - Click an icon card to open the **Preview Modal** and click **Copy HTML** (or enable **1-Click Copy** mode for direct copying).
3. **Open `starter-project/` in VS Code:**
   - Open the `starter-project/` folder in VS Code and launch **Live Server** (or open `index.html` directly) to see offline icons working immediately.

---

> [!IMPORTANT]
> ## Strict Rule: Local Practice vs. Live Deployment
>
> **Storing Font Awesome in ONE central folder outside your project works ONLY for local offline practice — NEVER deploy a live site pointing to a drive path on your PC (`C:\...`, `../fontawesome/`, or `file:///...`).**
>
> When publishing a project online (**GitHub Pages**, **Netlify**, **Vercel**), pick **one** of these two valid options:
> - **Option A — Keep Local Path Forever (Recommended):** Copy `assets/fontawesome/` directly inside that project folder so `./assets/fontawesome/css/...` works offline, in VS Code Live Server, **and** on live websites without changing a single line.
> - **Option B — Central Practice Locally, Live CDN on Deploy:** Keep one shared `fontawesome/` folder inside your outer practice workspace while learning, then swap the `<link>` tag in `<head>` to the official **Font Awesome 7.3.1 CDN** before pushing live.

### Setup Modes Comparison

| Setup Strategy | `<head>` Link Example | Offline | VS Code Live Server | GitHub Pages / Live Deploy |
| :--- | :--- | :---: | :---: | :---: |
| **1. Inside Project (`./assets/...`)** | `./assets/fontawesome/css/all.min.css` | Yes | Yes | **Yes (Zero edits)** |
| **2. Workspace Parent (`../`)** | `../fontawesome/css/all.min.css` | Yes | Only if outer parent folder is opened in VS Code | No (copy `assets/` or switch to CDN) |
| **3. Fixed PC Drive (`file://`)** | `file:///C:/Tools/fontawesome/css/all.min.css` | Direct double-click HTML only | Blocked by browser security | **Never works** |
| **4. Live Deploy CDN** | `https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.3.1/css/all.min.css` | No (Internet required) | Yes | **Yes** |

---

## Step-by-Step Local Setup Guide

### Step 1: Copy `assets/fontawesome/` into Your Project
Copy `starter-project/assets/fontawesome/` inside your own project folder (or switch to the **Offline Setup Guide** tab inside `font-awesome-offline-guide.html` to copy the exact PowerShell/Terminal command generated from your folder path):

```powershell
Copy-Item ".\starter-project\assets\fontawesome" ".\assets\fontawesome" -Recurse
```

Keep both `css/` and `webfonts/` inside the same `fontawesome/` directory because the CSS files load font glyphs via relative `../webfonts/` paths.

### Step 2: Link Font Awesome in HTML `<head>`

Choose **either** the simple 1-line setup or the 4-line modular setup:

**Option A — 1-Line Complete Setup (Simplest):**
```html
<link rel="stylesheet" href="./assets/fontawesome/css/all.min.css">
```

**Option B — 4-Line Modular Setup (Solid, Regular, Brands):**
```html
<link rel="stylesheet" href="./assets/fontawesome/css/fontawesome.css">
<link rel="stylesheet" href="./assets/fontawesome/css/solid.css">
<link rel="stylesheet" href="./assets/fontawesome/css/regular.css">
<link rel="stylesheet" href="./assets/fontawesome/css/brands.css">
```

**Option C — Live Deploy CDN (`7.3.1`, when publishing online without local files):**
```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.3.1/css/all.min.css">
```

### Step 3: Paste Icon Tags in HTML `<body>`
Search and copy icons from `font-awesome-offline-guide.html` and paste them wherever needed:

```html
<i class="fa-solid fa-house"></i>
<i class="fa-regular fa-user"></i>
<i class="fa-brands fa-github"></i>
<i class="fa-solid fa-rocket fa-bounce"></i>
```

### Step 4: Optional VS Code Autocomplete Extension
1. Press `Ctrl + Shift + X` in VS Code to open Extensions.
2. Install **Font Awesome** by **Thinker** (`Thinker.font-awesome` — supports Font Awesome 5, 6, and 7).
   - *Note:* Older "Font Awesome Auto-complete & Preview" (`Janne252.fontawesome-autocomplete`) only documents v4–v6 support.
3. Type `fa:` inside HTML and press `Ctrl + Space` for inline suggestions. *(The extension only assists typing in VS Code; your webpage still renders from the local CSS + webfonts offline.)*

### Step 5: Verify Offline
Disconnect your internet connection and reload `index.html`. If icons render cleanly with `200` network status on `css/` and `webfonts/`, your offline setup is complete.

---

## বাংলা সংক্ষিপ্ত নির্দেশিকা (শিক্ষার্থীদের জন্য)

১. **ডাউনলোড ও Extract:** GitHub থেকে **Download ZIP** করে (অথবা `git clone` দিয়ে) পুরো ফোল্ডারটি পিসিতে **Extract** করুন।  
২. **অফলাইন আইকন সার্চ ও কপি:** ইন্টারনেট ছাড়াই `font-awesome-offline-guide.html` ব্রাউজারে খুলুন। শুরুতেই ২৩৪টি জনপ্রিয় আইকন, **Topic Packs (68)** ট্যাবে `Animals`, `Weather`, `Food`, `Medical`, `Money (৳)` সহ সব প্যাক এবং সার্চ বারে যেকোনো আইকন খুঁজে প্রিভিউ দেখে **`Copy HTML`** করে সরাসরি VS Code-এ পেস্ট করতে পারবেন।  
৩. **Strict Rule (লোকাল বনাম লাইভ ডিপ্লয়):**  
   - একটি সেন্ট্রাল ফোল্ডারে (`../fontawesome/`) রেখে বারবার কপি ছাড়া **শুধু লোকাল প্র্যাকটিস** করা যায়—তবে বাইরের কোনো পিসি পাথ লাইভ ওয়েবসাইটে (GitHub Pages / Netlify) কাজ করবে না।  
   - লাইভ ডিপ্লয়ের সময় **হয়** প্রজেক্টের ভেতর `assets/fontawesome/` কপি করে `./assets/fontawesome/css/all.min.css` ব্যবহার করুন, **অথবা** `<head>`-এ লাইভ **CDN** লিংক (`7.3.1`) বসিয়ে দিন।  
৪. **অটো পাথ গাইড:** `font-awesome-offline-guide.html`-এর **Offline Setup Guide** ট্যাবে আপনার পিসির Extract করা পাথ অটোমেটিক দেখিয়ে দেয় এবং সব মোডের `<link>` কোড তৈরি করে দেয়।

---

## License

Font Awesome Free `7.3.1` is dual/multi-licensed by Fonticons, Inc. (Icons: CC BY 4.0, Fonts: SIL OFL 1.1, Code: MIT License). See [`starter-project/assets/fontawesome/LICENSE.txt`](./starter-project/assets/fontawesome/LICENSE.txt) for full details.
