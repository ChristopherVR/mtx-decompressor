<script setup lang="ts">
import { onBeforeUnmount, ref } from 'vue';
import { withBase } from 'vitepress';
import { version } from '../../../../package.json';
import GlyphStack from './GlyphStack.vue';

const install = 'npm install mtx-decompressor';
const feedback = ref('');
let reset: ReturnType<typeof setTimeout>;

async function copyInstall() {
	try {
		await navigator.clipboard.writeText(install);
		feedback.value = 'Copied!';
	} catch {
		feedback.value = 'Select the command to copy it manually.';
	}
	clearTimeout(reset);
	reset = setTimeout(() => { feedback.value = ''; }, 2400);
}

onBeforeUnmount(() => clearTimeout(reset));
</script>

<template>
	<div class="hero wrap">
		<div class="copy">
			<div class="heading">
				<h1>MTX <br />Decompressor</h1>
				<a class="version" href="https://github.com/ChristopherVR/mtx-decompressor/releases">v{{ version }}</a>
			</div>
			<p>
				Extract TrueType and OpenType fonts from MTX‑compressed EOT files.
				This TypeScript library runs in browsers and Node.js with zero dependencies.
			</p>
			<div class="actions">
				<a class="start" :href="withBase('/getting-started')">
					Get started
					<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 12h16m-7-7 7 7-7 7"/></svg>
				</a>
				<button class="install" type="button" @click="copyInstall" :aria-label="'Copy ' + install">
					<code>{{ install }}</code>
					<svg viewBox="0 0 24 24" aria-hidden="true">
						<path v-if="feedback === 'Copied!'" d="m5 12 5 5L20 6" />
						<g v-else>
							<rect x="8" y="8" width="12" height="13" rx="2"/>
							<path d="M15 5V4a1 1 0 0 0-1-1H5a2 2 0 0 0-2 2v10a1 1 0 0 0 1 1h1"/>
						</g>
					</svg>
					<span role="status">{{ feedback }}</span>
				</button>
			</div>
		</div>
		<GlyphStack />
	</div>
</template>

<style scoped>
.hero {
	display: grid;
	grid-template-columns: 54% 46%;
	align-items: center;
	padding-block: clamp(40px, 3.9vw, 64px);
}
.copy { position: relative; z-index: 1; }
.heading {
	position: relative;
	font-size: min(6.74vw, 95px);
}
h1 {
	font-size: inherit;
	font-weight: 720;
	line-height: .99;
	letter-spacing: -.032em;
	margin-left: -.055em;
}
.version {
	position: absolute;
	left: 34%;
	top: 16%;
	font-size: 13px;
	display: flex;
	align-items: center;
	gap: 7px;
	border-radius: 99px;
	border: 1px solid var(--line);
	padding: 0 11px;
	line-height: 26px;
	color: var(--muted);
	font-family: var(--vp-font-family-mono);
}
.version::before {
	content: '';
	width: 7px;
	height: 7px;
	border-radius: 50%;
	background: var(--orange);
}
.version:hover { border-color: var(--orange); }
p {
	max-width: min(27em, 97%);
	margin: 26px 0 34px;
	font-size: clamp(17px, 1.45vw, 21px);
	line-height: 1.55;
	letter-spacing: -.024em;
	color: var(--muted);
	text-wrap: balance;
}
.actions { flex-wrap: wrap; }
.actions, .actions > * {
	display: flex;
	align-items: center;
	gap: 14px;
}
.actions > * {
	white-space: nowrap;
	box-sizing: border-box;
	height: 52px;
	border-radius: 9px;
	justify-content: center;
	transition: background-color .2s, border-color .2s;
}
.actions svg {
	width: 20px;
	height: 20px;
	fill: none;
	stroke: currentColor;
	stroke-width: 1.8;
	stroke-linecap: round;
	stroke-linejoin: round;
}
.start {
	background: var(--orange);
	color: #161310;
	font-weight: 640;
	padding: 0 22px;
	letter-spacing: -.025em;
}
.start svg { transition: transform .22s; }
.start:hover { background: #ff6b38; }
.start:hover svg { transform: translateX(3px); }
.install {
	position: relative;
	padding: 0 16px;
	border: 1px solid color-mix(in srgb, var(--ink) 19%, transparent);
	font-size: 14px;
	letter-spacing: -.025em;
	background: var(--surface);
}
.install code { user-select: all; }
.install svg { color: var(--muted); width: 18px; }
.install:hover { border-color: var(--muted); }
.install span:not(:empty) {
	position: absolute;
	right: 0;
	bottom: calc(100% + 7px);
	padding: 4px 10px;
	border-radius: 6px;
	background: var(--ink);
	color: var(--paper);
	font-size: 13px;
}

@media (max-width: 1050px) {
	.actions { gap: 9px; }
	.actions > * { height: 46px; padding: 0 12px; gap: 8px; }
	.start { font-size: 15px; }
	.install { font-size: 12px; }
	p { max-width: 95%; }
}
@media (max-width: 767px) {
	.hero { grid-template-columns: 100%; padding-block: 42px 18px; gap: 28px; }
	.heading { font-size: min(13.1vw, 84px); }
	p { margin: 20px 0 24px; max-width: 32em; }
	.version { top: 12%; left: min(36%, 210px); line-height: 23px; font-size: 12px; }
}
@media (max-width: 440px), (min-width: 768px) and (max-width: 840px) {
	.actions > * { flex: auto; padding-inline: 8px; gap: 5px; }
	.start { font-size: 14px; }
	.install { font-size: 11px; }
	.start svg { width: 17px; }
}
@media (prefers-reduced-motion: reduce) {
	.start:hover svg { transform: none; }
}
</style>
