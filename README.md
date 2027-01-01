# 🕌 Samarkand Travel — A Guide to the Silk Road's Jewel

A one-page travel guide to **Samarkand, Uzbekistan** 🇺🇿: a history timeline, the city's landmarks and museums, and a photo gallery, all in **10 languages**. 🌍

Plain **HTML, CSS and JavaScript**. No build step, no dependencies. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Languages-10-blue.svg?style=for-the-badge" alt="10 languages">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

🌐 **Live demo:** [samarkand-travel.netlify.app](https://samarkand-travel.netlify.app/)

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 How to Use](#-how-to-use)
- [🚀 Getting Started](#-getting-started)
- [🌍 Languages](#-languages)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 📜 **History timeline** of Samarkand in seven steps, from Marakanda in the 8th century BC to the 1925–1939 capital years.
- 🏛 **Landmarks:** Registan Square, the Gur-Emir Mausoleum and the Bibi-Khanum Mosque, each with a photo and a short note.
- 🏺 **Museums:** the Afrosiab Museum and the Ulugbek Observatory Museum.
- 🖼 **Gallery** with a full-size image viewer (click a photo or press `Enter` on it; close with ×, a click outside or `Esc`).
- 🌍 **10 languages** in a header switcher; the choice is saved in `localStorage` and restored on the next visit, and Arabic and Persian switch the page to right-to-left.
- ✨ **Animations:** sections fade in on scroll, floating gold ornaments on a canvas, a parallax hero.
- 🧭 **Smooth scrolling** navigation, a header that changes on scroll and a back-to-top button.
- 📱 **Responsive** layout with a slide-in mobile menu.

## 📸 Screenshots

### 💻 Desktop

| Hero | History timeline |
| :---: | :---: |
| ![Hero](./screenshots/desktop-hero.webp) | ![History timeline](./screenshots/desktop-history.webp) |

| Landmarks | Museums |
| :---: | :---: |
| ![Landmarks](./screenshots/desktop-landmarks.webp) | ![Museums](./screenshots/desktop-museums.webp) |

| Gallery | Image viewer |
| :---: | :---: |
| ![Gallery](./screenshots/desktop-gallery.webp) | ![Image viewer](./screenshots/desktop-gallery-modal.webp) |

### 🌍 Languages

| Uzbek | Russian | Arabic |
| :---: | :---: | :---: |
| ![Uzbek](./screenshots/desktop-lang-uz.webp) | ![Russian](./screenshots/desktop-lang-ru.webp) | ![Arabic](./screenshots/desktop-lang-ar.webp) |

### 📱 Mobile

| Hero | Menu | History | Landmarks |
| :---: | :---: | :---: | :---: |
| ![Mobile hero](./screenshots/mobile-hero.webp) | ![Mobile menu](./screenshots/mobile-menu.webp) | ![Mobile history](./screenshots/mobile-history.webp) | ![Mobile landmarks](./screenshots/mobile-landmarks.webp) |

| Museums | Gallery | Image viewer | Uzbek |
| :---: | :---: | :---: | :---: |
| ![Mobile museums](./screenshots/mobile-museums.webp) | ![Mobile gallery](./screenshots/mobile-gallery.webp) | ![Mobile image viewer](./screenshots/mobile-gallery-modal.webp) | ![Mobile Uzbek](./screenshots/mobile-lang-uz.webp) |

## 🧭 How to Use

1. 🏠 Open the page and press **Explore Now**, or use the menu: **History**, **Landmarks**, **Museums**, **Gallery**.
2. 🌍 Pick a language in the switcher at the right of the header.
3. 🖼 Click any gallery photo to open it full size.
4. ⬆️ Use the round button in the corner to jump back to the top.

## 🚀 Getting Started

```bash
git clone https://github.com/Iqbolshoh/javascript-samarkand-travel.git
cd javascript-samarkand-travel
```

Open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## 🌍 Languages

English, Русский, Özbek, Тоҷикӣ, فارسی, العربية, हिन्दी, 中文, Deutsch and Français.

All texts live in `src/js/lang.js`. Every translatable element in `index.html` has a `data-lang-key` attribute; to add a language, copy the `en` block in `translations`, translate it, and add an `<option>` to the `.lang-select` list.

## 🗂 Structure

```
javascript-samarkand-travel/
├── index.html          # the whole page
├── favicon.ico
├── src/
│   ├── css/styles.css  # layout, theme, animations, mobile menu
│   ├── js/lang.js      # translations + language switcher
│   ├── js/main.js      # menu, smooth scroll, reveal, gallery viewer, ornaments
│   └── images/         # landmark, museum and gallery photos
└── screenshots/        # README screenshots
```

## 🛠 Tech Stack

- 🧱 **HTML5** — semantic single page
- 🎨 **CSS3** — Flexbox/Grid, keyframe animations, Google Fonts (Cormorant Garamond, Poppins)
- ⚙️ **Vanilla JavaScript** — IntersectionObserver, Canvas 2D, `localStorage`

## 🤝 Contributing

Contributions are welcome! 🎯 Ideas: more landmarks (Shah-i-Zinda, Ulugbek Observatory), a map, opening hours and ticket prices, more languages.

1. Fork the repository
2. Create a branch: `git checkout -b feature/my-idea`
3. Commit your changes and open a pull request

## 📄 License

This project is licensed under the [MIT License](./LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
