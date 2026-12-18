<p align="center">
  <img src="logo.svg" width="96" height="96" alt="">
</p>

<h1 align="center">Swishy</h1>

<p align="center">
  <b>Tiny, fast sliders from plain HTML.</b><br>
  Zero dependencies · under 3 kB of JavaScript for the core · accessible · works without a framework
</p>

<p align="center">
  <a href="https://swishyjs.github.io/swishy/docs.html"><b>Docs</b></a> ·
  <a href="https://swishyjs.github.io/swishy/demo/"><b>Demo</b></a> ·
  <a href="https://swishyjs.github.io/swishy/playground/"><b>Playground</b></a>
</p>

---

```html
<link rel="stylesheet" href="swishy.css">
<script src="swishy.iife.js" defer></script>

<section class="swishy" aria-label="Photos">
  <div><img src="1.jpg" width="800" height="600" alt="…"></div>
  <div><img data-src="2.jpg" width="800" height="600" alt="…"></div>
  <div><img data-src="3.jpg" width="800" height="600" alt="…"></div>
</section>
```

That's a working slider: arrows, dots, swipe, keyboard, loop and lazy images, with no JavaScript of your own. Slides per view, gap and peek are CSS variables; Focus, Fade and autoplay are one attribute each.

- **Fast:** native scrolling, no layout shift, and images that aren't on screen don't download.
- **Small:** no dependencies, so nothing else ships with it.
- **Accessible:** follows the WAI-ARIA carousel pattern, with a pause button, keyboard support and reduced motion.
- **Safe:** no `eval` or `innerHTML`; works under a strict Content Security Policy.
