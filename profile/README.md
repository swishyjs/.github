<p align="center">
  <img src="logo.svg" width="96" height="96" alt="">
</p>

<h1 align="center">Swishy</h1>

<p align="center">
  <b>Tiny, fast sliders from plain HTML.</b><br>
  Zero dependencies · under 3 kB of JavaScript for the core · accessible · works without a framework
</p>

<p align="center">
  <a href="https://swishyjs.github.io/swishy/">Website</a> ·
  <a href="https://swishyjs.github.io/swishy/docs.html">Docs</a> ·
  <a href="https://swishyjs.github.io/swishy/compare.html">Compare</a> ·
  <a href="https://github.com/swishyjs/swishy">Code</a>
</p>

---

```html
<link rel="stylesheet" href="swishy.css">
<script src="swishy.iife.js" defer></script>

<div class="swishy">
  <img src="1.jpg" alt="…">
  <img src="2.jpg" alt="…">
  <img src="3.jpg" alt="…">
</div>
```

That's a working slider: arrows, dots, swipe, keyboard and loop, with no CSS or JS of your own.

- **Fast:** native scrolling, no layout shift, and images that aren't on screen don't download.
- **Small:** no dependencies, so nothing else ships with it.
- **Accessible:** follows the WAI-ARIA carousel pattern, with a pause button, keyboard support and reduced motion.
- **Safe:** no `eval` or `innerHTML`; works under a strict Content Security Policy.
