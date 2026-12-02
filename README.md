# AGR 16 Agri-Drone Landing Page — Scroll-Driven Animation

> Responsive marketing site for an agricultural drone, with a **scroll-scrubbed 61-frame image sequence** rendered on `<canvas>`, a Swiper testimonial slider and an animated mobile menu — in plain HTML, CSS and JavaScript.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Swiper](https://img.shields.io/badge/Swiper-8-6332F6?logo=swiper&logoColor=white)

## Highlights

- **Scroll-scrubbed product animation** — 61 PNG frames preloaded and drawn to a 2560×1440 `<canvas>`; the frame index follows scroll position via `requestAnimationFrame` (the Apple product-page technique)
- **Sections** — hero, about, scope, AGR 16 feature cards, why choose us, testimonials, contact
- **Testimonial carousel** with Swiper.js
- **Responsive navigation** — hamburger toggle with staggered link fade-in
- No framework, no build step

## Core technique

```js
window.addEventListener('scroll', () => {
  const fraction = html.scrollTop / (html.scrollHeight - window.innerHeight);
  const frame = Math.min(frameCount - 1, Math.ceil(fraction * frameCount));
  requestAnimationFrame(() => updateImage(frame + 1));
});
```

## Structure

```
Nevar System/
├── home.html          # page markup
├── home.css           # layout, responsive breakpoints, nav animation
├── home.js            # canvas image sequence + hamburger menu
├── Imagesequence/     # 61 animation frames
└── assets/            # logos, photos, drone graphics
```

## Run

```bash
git clone https://github.com/AnbuAnan/NeverSystem_web.git
open "NeverSystem_web/Nevar System/home.html"
```

## Author

**Anand Gandhi** — Flutter Developer · [GitHub](https://github.com/AnbuAnan) · [LinkedIn](https://linkedin.com/in/anandg2712)
