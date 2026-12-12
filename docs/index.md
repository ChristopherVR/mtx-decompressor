---
layout: page
sidebar: false
outline: false
pageClass: landing
titleTemplate: MicroType Express font decompression
---

<script setup>
import HomeHero from './.vitepress/theme/components/HomeHero.vue'
import LiveDemo from './.vitepress/theme/components/LiveDemo.vue'
</script>

<main>
  <HomeHero />

<section id="live-demo" class="band demo" aria-labelledby="demo-title">
<div class="split wrap">
  <div class="intro">
    <h2 id="demo-title">Live demo</h2>
    <p>Extract a font from an EOT file, preview the result and download it.</p>
    <div class="privacy">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true">
        <rect x="4.5" y="10" width="15" height="11" rx="2" />
        <path d="M8 10V7a4 4 0 1 1 8 0v3m-4 4v3" />
      </svg>
      Files stay in your browser
    </div>
  </div>
  <LiveDemo />
</div>
</section>

<section class="band" aria-labelledby="example">
<div class="split wrap">
  <div class="intro">
    <h2 id="example">Quick start</h2>
    <p>Pass the file bytes to <code>eotToTtf</code> to get a font you can load with <code>FontFace</code> or save to disk.</p>
    <a href="./usage">More examples →</a>
  </div>
  <div class="vp-doc">

```ts
import { eotToTtf } from 'mtx-decompressor';

const bytes = new Uint8Array(
  await file.arrayBuffer()
);
const font = eotToTtf(bytes);
```

  </div>
</div>
</section>

<section class="band" aria-labelledby="pipeline">
<div class="split wrap">
  <div class="intro">
    <h2 id="pipeline">Under the hood</h2>
    <a href="./how-it-works">How MTX works →</a>
  </div>
  <dl class="pipeline">
    <dt>Read the EOT container</dt>
    <dd>Recover the font data even when the header version and layout disagree. Apply the file’s compression and XOR flags.</dd>
    <dt>Decode MicroType Express</dt>
    <dd>Expand the LZCOMP streams with adaptive Huffman coding and rebuild the font tables, including <code>hdmx</code> and <code>VDMX</code> metrics.</dd>
    <dt>Assemble the font</dt>
    <dd>Write an SFNT with aligned tables and new checksums, preserving TrueType or OpenType/CFF outlines.</dd>
  </dl>
</div>
</section>
</main>
