<a href="https://github.com/michelecampofredano/michele.campofredano">
  <img src="https://img.shields.io/badge/LANG-IT-87CEEB?style=for-the-badge" alt="Leggi in Italiano">
</a>

# Michele Campofredano — Personal Portfolio

Single-page static website (SPA) dedicated to my personal portfolio and biography, designed with a minimal editorial layout inspired by *Matej Latin*'s style and native dark mode support.

## 🛠️ Tech Stack

* **Semantic HTML5**: Accessible structure with smooth scrolling (`scroll-smooth`) and section anchor navigation.
* **Tailwind CSS (via CDN)**: Utility-first framework configured with a custom color palette and fonts directly inside `<head>`, with no need for bundlers or build steps.
* **Google Fonts**: Typography pairing between **Inter** (geometric sans-serif for headings and navigation menu) and **Lora** (editorial serif for body content).
* **Vanilla JavaScript**: Lightweight client-side logic for theme persistence (Dark/Light Mode) and interface interactivity.

## 📐 Architecture & Features

* **Two-Column Layout**:
  * **Sticky Sidebar**: Contains the avatar (Base64-encoded for instant loading), a brief bio, a lowercase *bold* navigation menu, and the theme toggle.
  * **Editorial Content Area**: Vertical sections navigable via anchor links (`#about`, `#esperienza`, `#progetti`, `#calisthenics`, `#ballo`, `#team-building`, `#impegni-sociali`) with support for embedded multimedia content (YouTube Shorts).
* **Editorial Design System**: Custom palette inspired by printed paper (`paper`, `offwhite`, `ink`, `muted`) with dedicated dark theme variants (`darkpaper`, `darkoffwhite`, `darkink`).
* **FOUC Prevention (Flash of Unstyled Content)**: An inline script in the `<head>` reads `localStorage` before the `<body>` renders, immediately applying the `.dark` class to prevent visual flickering on load.
* **Dismissible Info Banner**: Discreet top notice with quick navigation instructions, removable from the DOM with a single click.
* **English Version**: Toggle button next to the dark mode switch to view the English version of the portfolio. Upon page refresh, it automatically reverts to the default Italian language.

## 🚀 Usage & Customization

The project is completely self-contained and has no server dependencies.
*(Optional)* To replace the avatar in the sidebar, change the `src` attribute of the `<img>` tag inside `<aside>` with the path to a local `.webp` or `.jpg` file.

---

## 🌐 Personal Portfolio & Mission

Visit the live website: **[michelecampofredano.it](https://michelecampofredano.github.io/michele.campofredano/)**