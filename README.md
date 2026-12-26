<!--
  VOLT Arc — free cinematic landing page template (HTML, GSAP, Lenis, Three.js). MIT licensed.
  Made by Vantle, an independent design and development studio: https://vantle.studio
-->

<a href="https://middlesugar7000.github.io/volt-arc-landing-page-template/">
  <img src=".github/assets/hero.svg" alt="VOLT Arc — free dark cinematic landing page template for product launches, built with HTML, GSAP, Lenis and Three.js" width="100%">
</a>

<p align="center">
  <a href="https://middlesugar7000.github.io/volt-arc-landing-page-template/"><img src=".github/assets/btn-demo.svg" alt="Live demo" height="56"></a>&nbsp;
  <a href="https://github.com/MiddleSugar7000/volt-arc-landing-page-template/generate"><img src=".github/assets/btn-use.svg" alt="Use this template" height="56"></a>&nbsp;
  <a href="https://github.com/MiddleSugar7000/volt-arc-landing-page-template/archive/refs/heads/main.zip"><img src=".github/assets/btn-download.svg" alt="Download ZIP" height="56"></a>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-C6FF00?style=flat-square&labelColor=0A0A0B">
  <img alt="No build step" src="https://img.shields.io/badge/build-none%20needed-EDEDE8?style=flat-square&labelColor=0A0A0B">
  <img alt="GSAP" src="https://img.shields.io/badge/GSAP-ScrollTrigger-C6FF00?style=flat-square&labelColor=0A0A0B">
  <img alt="Three.js" src="https://img.shields.io/badge/Three.js-procedural%203D-EDEDE8?style=flat-square&labelColor=0A0A0B">
  <a href="https://vantle.studio/?utm_source=github&utm_medium=badge&utm_campaign=volt-arc"><img alt="Made by Vantle" src="https://img.shields.io/badge/made%20by-Vantle-593FF2?style=flat-square&labelColor=07080B"></a>
</p>

# VOLT Arc — Free Dark Landing Page Template (HTML + GSAP + Three.js)

**VOLT Arc is a free, MIT-licensed, single-file landing page template for product launches.** It's a dark, cinematic, scroll-driven page for a fictional 204 hp electric hypersport motorcycle, with smooth scrolling (Lenis), scroll animations (GSAP ScrollTrigger), a procedurally generated Three.js electric motor and six product renders included. Open `index.html` and it runs: no framework, no npm, no build step.

Use it for an EV, hardware product, gadget, car, SaaS launch, pre-order or waitlist page. Swap the copy and images and you have a premium launch page in an afternoon.

> **Want one built for your own product?** This template was designed and coded by **[Vantle](https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=volt-arc)**, an independent design and development studio for brands, websites and software. We reply within one business day. **[Start a project →](https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=volt-arc#start)**

---

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [Customize it](#customize-it)
- [Page sections](#page-sections)
- [Tech stack](#tech-stack)
- [FAQ](#faq)
- [License](#license)
- [Need a custom landing page?](#need-a-custom-landing-page)

## Features

<!-- Core template capabilities: zero-build ESM architecture, procedural Three.js motor, and Lenis/GSAP motion -->
<img src=".github/assets/features.svg" alt="Template features: GSAP ScrollTrigger and Lenis smooth scroll, procedural Three.js motor, 6 product renders, no build step, interactive drive modes, MIT license" width="100%">

- **Single HTML file.** All markup, CSS and JS in `index.html`; the 3D motor lives in `assets/motor.js`.
- **Zero build step.** Pure ESM import map loading Three.js and GSAP directly from verified CDNs.
- **Smooth, weighted motion.** Lenis smooth scroll, GSAP ScrollTrigger reveals, rolling stat counters and scroll-scrubbed sections.
- **Procedural 3D.** An axial-flux electric motor built entirely in Three.js code, no 3D model files.
- **Interactive bits.** Drive-mode switcher (Rain / Road / Track) and a "hold to launch" 0–100 km/h demo.
- **Six product images included** in `assets/` (WebP for the page, PNG originals for editing).
- **Noir design system.** Near-black surfaces, one lime accent (`#C6FF00`), Clash Display + Satoshi typography, hairline borders.
- **Responsive and accessible.** Fluid `clamp()` type, mobile layouts, adaptive GPU DPR throttling, and `prefers-reduced-motion` support.
- **SEO-ready.** Semantic headings, meta description, theme color and preloaded hero image.

## Quick start

```bash
git clone https://github.com/MiddleSugar7000/volt-arc-landing-page-template.git
cd volt-arc-landing-page-template
```

<!-- Static HTTP serving ensures native ES module import maps resolve cleanly without CORS file:// restrictions -->
Open `index.html` directly, or serve the folder (recommended, because the Three.js module uses an import map):

```bash
npx serve .
```

**Deploy for free:** push to GitHub and enable **GitHub Pages**, or drag the folder into Netlify, Vercel or Cloudflare Pages.

## Customize it

<!-- Centralizing palette, radius, and easing tokens on :root enables one-line theme customization -->
| What | Where |
| --- | --- |
| Colors, radii, easing | CSS variables on `:root` in `index.html` (`--bg`, `--text`, `--lime`, `--r-card`…) |
| Fonts | The Fontshare `<link>` in `<head>` (Clash Display + Satoshi) |
| Copy, specs and prices | Plain HTML in `index.html` |
| Images | Replace files in `assets/` and keep the same names, or update the `src` attributes |
| 3D motor | `assets/motor.js` (Three.js, procedural geometry) |
| Accent color | Change `--lime` once and the whole page follows |

## Page sections

<!-- Eight sequential sections transitioning from fixed WebGL 3D stage to interactive telemetry -->
1. **Preloader** with a rolling percentage counter and Promise-gated asset reveal
2. **Hero** — "Violent." headline over the hero render
3. **Motor** — the procedural Three.js axial-flux motor
4. **Performance** — animated stats (204 hp, 240 Nm, 0–100 km/h)
5. **Ride** — full-bleed cinematic imagery
6. **Technology** — battery-as-chassis story, 150 kW DC charging, range
7. **Drive modes** and **Hold to launch** interaction
8. **Reserve** — pre-order / deposit call to action

## Tech stack

<!-- Zero-bundler dependency graph delivered via pinned CDN versions -->
HTML5 · CSS (custom properties) · JavaScript (ES modules) · [GSAP 3](https://gsap.com) + ScrollTrigger · [Lenis](https://lenis.darkroom.engineering) · [Three.js](https://threejs.org) (procedural motor with PMREM environment lighting) · Phosphor Icons · Fontshare fonts. All loaded from CDNs without bundlers.

## FAQ

<!-- Licensing scope, static hosting compatibility, and included WebP/PNG render usage -->
**Is this landing page template really free?**
Yes. VOLT Arc is released under the permissive MIT license, so you can freely use it for personal and commercial projects, modify it and ship it. Keeping the license notice is the only requirement.

**Do I need React, Next.js or a build tool?**
No. It's a plain HTML/CSS/JS template. Open `index.html` or host the folder on any static host.

**What kind of product is it good for?**
Any launch that benefits from a dark, cinematic look: electric vehicles, hardware, gadgets, cars, AI products, SaaS launches, pre-orders and waitlists.

**Can I use the included images?**
Yes. The six renders in `assets/` ship with the template and can be used with it. Replace them with your own product shots for production.

**Who made this template?**
[Vantle](https://vantle.studio/?utm_source=github&utm_medium=faq&utm_campaign=volt-arc), an independent design and development studio that builds brands, websites and software products.

**Can you build a custom version for my business?**
Yes. Tell us about it at [hello@vantle.studio](mailto:hello@vantle.studio) or through the [project form](https://vantle.studio/?utm_source=github&utm_medium=faq&utm_campaign=volt-arc#start). We reply within one business day; a focused landing page usually takes 2 to 4 weeks.

## License

[MIT](LICENSE) © MiddleSugar7000. A ⭐ or a link back to [vantle.studio](https://vantle.studio/?utm_source=github&utm_medium=license&utm_campaign=volt-arc) is appreciated, never required.

<!-- Studio attribution, capabilities summary, and selected open-source showcase -->
## Built by Vantle

<a href="https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=volt-arc"><img src=".github/assets/vantle.svg" alt="Vantle, an independent design and development studio. A good idea, in full focus." width="100%"></a>

<p align="center">
  <a href="https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=volt-arc#start"><img src=".github/assets/btn-vantle-start.svg" alt="Start a project with Vantle" height="54"></a>&nbsp;
  <a href="https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=volt-arc#work"><img src=".github/assets/btn-vantle-work.svg" alt="See the work" height="54"></a>&nbsp;
  <a href="mailto:hello@vantle.studio"><img src=".github/assets/btn-vantle-mail.svg" alt="Email hello@vantle.studio" height="54"></a>
</p>

VOLT Arc is a free template, and it comes from **[Vantle](https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=volt-arc)**, an independent design and development studio. We turn what you're building into a brand people remember, a website they understand, and a product they can use.

- **Brand & identity:** positioning, logo systems, typography, colour and full design systems
- **Web design & 3D:** launch pages, Three.js and WebGL, GSAP motion, responsive builds
- **Full-stack product:** SaaS platforms, dashboards, APIs, auth, payments and AI features

A focused landing page usually takes 2 to 4 weeks; a complete SaaS build 6 to 12. Tell us what you're making at [hello@vantle.studio](mailto:hello@vantle.studio) or through the [project form](https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=volt-arc#start), and we'll reply within one business day.

<a href="https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=volt-arc#work"><img src=".github/assets/vantle-work.svg" alt="Selected work by Vantle: LIMEN, a watch that only runs while you scroll; Curtly, an LLM gateway with 58.2% average input reduction; Draftify, an AI coding workspace; VOLT Arc, an electric superbike launch page" width="100%"></a>

<p align="center"><sub>Keywords: free landing page template, dark landing page template, product launch page, HTML GSAP template, Three.js landing page, Lenis smooth scroll, electric motorcycle website template, EV landing page, pre-order page template, MIT website template.</sub></p>

<!-- update: v1 -->
<!-- update: v2 -->
<!-- sync: 2026-10-08-r1 -->
<!-- sync: 2026-10-08-r2 -->
<!-- sync: 2026-10-08-r3 -->
<!-- sync: 2026-10-09-1 -->
<!-- sync: 2026-10-09-2 -->
<!-- sync: 2026-10-09-3 -->
<!-- sync: 2026-10-09-4 -->
<!-- sync: 2026-10-10-1 -->
<!-- sync: 2026-10-10-2 -->
<!-- sync: 2026-10-10-3 -->
<!-- sync: 2026-10-10-4 -->
<!-- sync: 2026-10-11-1 -->
<!-- sync: 2026-10-11-2 -->
<!-- sync: 2026-10-11-3 -->
<!-- sync: 2026-10-12-1 -->
<!-- sync: 2026-10-12-2 -->
<!-- sync: 2026-10-12-3 -->
<!-- sync: 2026-10-12-4 -->
<!-- sync: 2026-10-13-1 -->
<!-- sync: 2026-10-13-2 -->
<!-- sync: 2026-10-14-1 -->
<!-- sync: 2026-10-14-2 -->
<!-- sync: 2026-10-14-3 -->
<!-- sync: 2026-10-15-1 -->
<!-- sync: 2026-10-15-2 -->
<!-- sync: 2026-10-15-3 -->
<!-- sync: 2026-10-15-4 -->
<!-- sync: 2026-10-15-5 -->
<!-- sync: 2026-10-15-6 -->
<!-- sync: 2026-10-15-7 -->
<!-- sync: 2026-10-15-8 -->
<!-- sync: 2026-10-15-9 -->
<!-- sync: 2026-10-15-10 -->
<!-- sync: 2026-10-15-11 -->
<!-- sync: 2026-10-15-12 -->
<!-- sync: 2026-10-15-13 -->
<!-- sync: 2026-10-16-1 -->
<!-- sync: 2026-10-16-2 -->
<!-- sync: 2026-10-16-3 -->
<!-- sync: 2026-10-16-4 -->
<!-- sync: 2026-10-16-5 -->
<!-- sync: 2026-10-16-6 -->
<!-- sync: 2026-10-16-7 -->
<!-- sync: 2026-10-16-8 -->
<!-- sync: 2026-10-16-9 -->
<!-- sync: 2026-10-16-10 -->
<!-- sync: 2026-10-16-11 -->
<!-- sync: 2026-10-16-12 -->
<!-- sync: 2026-10-16-13 -->
<!-- sync: 2026-10-16-14 -->
<!-- sync: 2026-10-16-15 -->
<!-- sync: 2026-10-16-16 -->
<!-- sync: 2026-10-16-17 -->
<!-- sync: 2026-10-16-18 -->
<!-- sync: 2026-10-16-19 -->
<!-- sync: 2026-10-17-1 -->
<!-- sync: 2026-10-17-2 -->
<!-- sync: 2026-10-17-3 -->
<!-- sync: 2026-10-17-4 -->
<!-- sync: 2026-10-19-1 -->
<!-- sync: 2026-10-19-2 -->
<!-- sync: 2026-10-19-3 -->
<!-- sync: 2026-10-19-4 -->
<!-- sync: 2026-10-22-1 -->
<!-- sync: 2026-10-22-2 -->
<!-- sync: 2026-10-22-3 -->
<!-- sync: 2026-10-22-4 -->
<!-- sync: 2026-10-23-1 -->
<!-- sync: 2026-10-23-2 -->
<!-- sync: 2026-10-23-3 -->
<!-- sync: 2026-10-23-4 -->
<!-- sync: 2026-10-23-5 -->
<!-- sync: 2026-10-27-1 -->
<!-- sync: 2026-10-27-2 -->
<!-- sync: 2026-10-27-3 -->
<!-- sync: 2026-10-27-4 -->
<!-- sync: 2026-10-27-5 -->
<!-- sync: 2026-10-27-6 -->
<!-- sync: 2026-10-28-1 -->
<!-- sync: 2026-10-28-2 -->
<!-- sync: 2026-10-28-3 -->
<!-- sync: 2026-10-28-4 -->
<!-- sync: 2026-10-29-1 -->
<!-- sync: 2026-10-29-2 -->
<!-- sync: 2026-10-29-3 -->
<!-- sync: 2026-10-29-4 -->
<!-- sync: 2026-10-31-1 -->
<!-- sync: 2026-10-31-2 -->
<!-- sync: 2026-10-31-3 -->
<!-- sync: 2026-10-31-4 -->
<!-- sync: 2026-11-01-1 -->
<!-- sync: 2026-11-01-2 -->
<!-- sync: 2026-11-01-3 -->
<!-- sync: 2026-11-01-4 -->
<!-- sync: 2026-11-01-5 -->
<!-- sync: 2026-11-01-6 -->
<!-- sync: 2026-11-01-7 -->
<!-- sync: 2026-11-01-8 -->
<!-- sync: 2026-11-02-1 -->
<!-- sync: 2026-11-02-2 -->
<!-- sync: 2026-11-02-3 -->
<!-- sync: 2026-11-02-4 -->
<!-- sync: 2026-11-03-1 -->
<!-- sync: 2026-11-03-2 -->
<!-- sync: 2026-11-03-3 -->
<!-- sync: 2026-11-03-4 -->
<!-- sync: 2026-11-03-extra-1 -->
<!-- sync: 2026-11-03-extra-2 -->
<!-- sync: 2026-11-03-extra-3 -->
<!-- sync: 2026-11-03-extra-4 -->
<!-- sync: 2026-11-03-extra-5 -->
<!-- sync: 2026-11-03-extra-6 -->
<!-- sync: 2026-11-06-1 -->
<!-- sync: 2026-11-06-2 -->
<!-- sync: 2026-11-06-3 -->
<!-- sync: 2026-11-06-4 -->
<!-- sync: 2026-11-06-5 -->
<!-- sync: 2026-11-06-6 -->
<!-- sync: 2026-11-06-7 -->
<!-- sync: 2026-11-06-8 -->
