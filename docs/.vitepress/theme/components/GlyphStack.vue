<script setup lang="ts">
import { ref } from 'vue';

const compressed = ref(false);
const layers = [
	{ x: 148, y: -92, fill: 'none', stroke: 'currentColor', dash: '4 4' },
	{ x: 126, y: -78, fill: 'var(--paper)', stroke: 'currentColor' },
	{ x: 104, y: -65, fill: 'var(--paper)', stroke: 'currentColor' },
	{ x: 83, y: -52, fill: 'var(--paper)', stroke: 'currentColor' },
	{ x: 64, y: -40, fill: 'var(--ink)' },
	{ x: 46, y: -29, fill: 'var(--paper)', stroke: 'currentColor' },
	{ x: 29, y: -18, fill: 'var(--ink)' },
	{ x: 14, y: -9, fill: 'var(--paper)', stroke: 'currentColor' },
	{ x: 0, y: 0, fill: 'var(--orange)' },
];
</script>

<template>
	<button
		type="button"
		class="specimen"
		:class="{ compressed }"
		:aria-label="compressed ? 'Expand glyph layers' : 'Compress glyph layers'"
		@click="compressed = !compressed"
	>
		<svg class="drawing" viewBox="0 0 560 470" fill="none" aria-hidden="true">
			<defs>
				<!-- An original two-storey a. The counter stays open through every layer. -->
				<path id="glyph" fill-rule="evenodd" d="
					M164 268 C142 296 116 309 78 309 C28 309 0 282 0 240
					C0 180 49 155 161 133 V80 C161 33 149 15 116 15
					C88 15 66 27 63 41 C91 40 108 56 108 81
					C108 107 89 124 61 124 C34 124 13 106 13 77
					C13 29 67 0 138 0 C227 0 256 30 256 100 V246
					C256 270 260 278 271 278 C281 278 287 270 292 247
					L305 251 C300 292 277 309 234 309 C194 309 174 295 164 268 Z
					M161 149 C109 162 94 184 94 228 C94 261 103 276 123 276
					C145 276 161 253 161 225 Z"/>
				<path id="cross" d="M-6 0H6 M0-6V6"/>
			</defs>

			<g stroke="currentColor" opacity=".52" stroke-width="1.3">
				<use href="#cross" x="27" y="42"/>
				<use href="#cross" x="533" y="42"/>
				<use href="#cross" x="27" y="428"/>
				<use href="#cross" x="533" y="428"/>
			</g>

			<g transform="translate(60 101)">
				<g stroke="currentColor" stroke-dasharray="4 5" opacity=".42">
					<path d="M-20 321 192 189 M270 372 480 241 M-17 97 180 -26"/>
					<path d="M0 153V347 M148 -75V221 M-25 305l373 59 M90 -101l385 61"/>
				</g>
				<g v-for="layer in layers" :key="layer.x" class="sheet"
					:style="{
						'--x': layer.x + 'px', '--y': layer.y + 'px',
					}">
					<use href="#glyph" transform="skewY(9)" :fill="layer.fill"
						:stroke="layer.stroke" :stroke-dasharray="layer.dash" stroke-width="1.6" />
				</g>
			</g>
		</svg>
		<span class="toggle">
			<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-linejoin="round" stroke-linecap="round" stroke-width="1.7" aria-hidden="true">
				<path v-if="compressed" d="M14 4h6v6m0-6-7 7M4 14v6h6m-6 0 7-7"/>
				<path v-else d="M20 10h-6V4m0 6 7-7M4 14h6v6m0-6-7 7"/>
			</svg>
		</span>
	</button>
</template>

<style scoped>
.specimen {
	position: relative;
	display: block;
	width: 100%;
	color: var(--ink);
	isolation: isolate;
}
.specimen::before {
	content: '';
	position: absolute;
	inset: -9% -10%;
	z-index: -1;
	background: radial-gradient(circle, currentColor .9px, transparent 1.1px) center / 18px 18px;
	opacity: .2;
	mask-image: radial-gradient(ellipse, black 40%, transparent 72%);
}
.drawing { width: 100%; overflow: visible; }
.sheet {
	transform: translate(var(--x), var(--y));
	transition: transform .85s cubic-bezier(.2,.8,.2,1);
	animation: unfold 1.45s cubic-bezier(.2,.85,.22,1);
}
@media (hover: hover) and (prefers-reduced-motion: no-preference) {
	.specimen:not(.compressed):hover .sheet {
		transform: translate(calc(var(--x) * 1.21 - 16px), calc(var(--y) * 1.21 + 10px));
	}
}
.compressed .sheet { transform: translate(74px, -46px); }
@keyframes unfold {
	0%, 12% { transform: translate(74px, -46px); }
}
.toggle {
	position: absolute;
	right: 10%;
	bottom: 4.5%;
	display: grid;
	place-items: center;
	width: 38px;
	height: 38px;
	background: var(--paper);
	border: 1px solid var(--line);
	border-radius: 50%;
	transition: background .2s, color .2s;
}
.toggle svg { width: 19px; }
.specimen:hover .toggle { background: var(--ink); color: var(--paper); }
@media (max-width: 767px) {
	.specimen { width: min(94%, 380px); justify-self: center; }
	.specimen::before { inset: -5%; }
	.toggle { right: 11%; bottom: 2%; }
}
@media (prefers-reduced-motion: reduce) {
	.sheet { animation: none; transition: none; }
}
</style>
