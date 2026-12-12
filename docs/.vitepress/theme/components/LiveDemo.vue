<script setup lang="ts">
/**
 * In-browser demo: pick or drop an .eot file, decompress it with the library,
 * show metrics, offer the font as a download and preview text in the
 * recovered font.
 *
 * The library is imported from the repository source, so the docs build does
 * not depend on a published package.
 */
import { onBeforeUnmount, ref, shallowRef } from 'vue';
import { decompressMtx, parseEotMetadata } from '../../../../src/index';

type Tone = 'idle' | 'busy' | 'ok' | 'error';

const fileInput = ref<HTMLInputElement | null>(null);
const dragging = ref(false);
const status = ref('');
const tone = ref<Tone>('idle');
const rows = ref<Array<[string, string]>>([]);
const downloadUrl = ref<string | null>(null);
const downloadName = ref('font.ttf');
const fontFamily = ref('serif');
const sampleText = ref('The quick brown fox jumps over the lazy dog 0123456789');
let generation = 0;
const preview = shallowRef<FontFace>();

function setStatus(message: string, nextTone: Tone): void {
	status.value = message;
	tone.value = nextTone;
}

function formatBytes(n: number): string {
	if (n < 1024) {
		return `${n} B`;
	}
	if (n < 1024 * 1024) {
		return `${(n / 1024).toFixed(1)} KiB`;
	}
	return `${(n / (1024 * 1024)).toFixed(2)} MiB`;
}

function revoke(): void {
	if (preview.value) {
		document.fonts.delete(preview.value);
		preview.value = undefined;
	}
	if (downloadUrl.value !== null) {
		URL.revokeObjectURL(downloadUrl.value);
		downloadUrl.value = null;
	}
}

function readNumGlyphs(font: Uint8Array): number | undefined {
	if (font.length < 12) {
		return undefined;
	}
	const view = new DataView(font.buffer, font.byteOffset, font.byteLength);
	const numTables = view.getUint16(4, false);
	for (let i = 0, dir = 12; i < numTables && dir + 16 <= font.length; i++, dir += 16) {
		const tag = String.fromCharCode(font[dir], font[dir + 1], font[dir + 2], font[dir + 3]);
		if (tag === 'maxp') {
			const offset = view.getUint32(dir + 8, false);
			return offset + 6 <= font.length ? view.getUint16(offset + 4, false) : undefined;
		}
	}
	return undefined;
}

async function handleFile(file: File): Promise<void> {
	const current = ++generation;
	setStatus(`Reading "${file.name}"…`, 'busy');
	rows.value = [];
	revoke();
	try {
		const buffer = await file.arrayBuffer();
		if (current !== generation) return;
		const meta = parseEotMetadata(new Uint8Array(buffer));
		const fontData = new Uint8Array(buffer, meta.fontDataOffset, meta.fontDataSize);
		const t0 = performance.now();
		const ttf = decompressMtx(fontData, { compressed: meta.compressed, encrypted: meta.encrypted });
		const elapsed = performance.now() - t0;

		const copy = ttf.slice();
		const cff = String.fromCharCode(...copy.subarray(0, 4)) === 'OTTO';
		const extension = cff ? 'otf' : 'ttf';
		downloadUrl.value = URL.createObjectURL(new Blob([copy], { type: `font/${extension}` }));
		downloadName.value = `${file.name.replace(/\.eot$/i, '')}.${extension}`;
		rows.value = [
			['Source file', `${file.name} (${formatBytes(buffer.byteLength)})`],
			['Font name', `${meta.fullName || meta.familyName || 'n/a'} (EOT v${meta.version})`],
			['MTX blob (input)', formatBytes(fontData.length)],
			[cff ? 'OpenType (output)' : 'TrueType (output)', formatBytes(ttf.length)],
			['MTX compression', meta.compressed ? 'Yes' : 'No'],
			['Font obfuscation', meta.encrypted ? 'XOR 0x50 (decoded)' : 'None declared'],
			['Embedding permission bits', `0x${meta.permissions.toString(16).padStart(4, '0')}`],
			['Glyph count', readNumGlyphs(ttf)?.toString() ?? 'n/a'],
			['Decompress time', `${elapsed.toFixed(2)} ms`],
		];

		try {
			const family = `MtxDemoFont${generation}`;
			const face = new FontFace(family, copy.buffer);
			await face.load();
			if (current !== generation) return;
			document.fonts.add(face);
			preview.value = face;
			fontFamily.value = `"${family}", serif`;
			setStatus(`Decompressed "${file.name}" in ${elapsed.toFixed(1)} ms.`, 'ok');
		} catch {
			if (current !== generation) return;
			setStatus(
				`Decompressed "${file.name}". The browser could not preview this font, but the download is ready.`,
				'ok',
			);
		}
	} catch (err) {
		if (current !== generation) return;
		setStatus(err instanceof Error ? err.message : String(err), 'error');
	}
}

function onFileChange(): void {
	const input = fileInput.value;
	const file = input?.files?.[0];
	if (input && file) {
		input.value = '';
		void handleFile(file);
	}
}

function onDrop(event: DragEvent): void {
	dragging.value = false;
	const file = event.dataTransfer?.files?.[0];
	if (file !== undefined) {
		void handleFile(file);
	}
}

onBeforeUnmount(() => {
	generation++;
	revoke();
});
</script>

<template>
	<div class="live-demo">
		<label
			class="drop-zone"
			:class="{ dragging, compact: downloadUrl }"
			@dragover.prevent="dragging = true"
			@dragleave="dragging = false"
			@drop.prevent="onDrop"
		>
			<input ref="fileInput" type="file" accept=".eot" data-testid="file-input"
				aria-label="Choose an EOT file" @change="onFileChange" />
			<svg width="68" height="64" viewBox="0 0 68 64" aria-hidden="true" stroke-linejoin="round">
				<rect class="back" x="14" y="11" width="35" height="43" rx="5"
					fill="var(--vp-c-brand-soft)" stroke="var(--orange)" stroke-width="1.6" />
				<g class="front" stroke="currentColor" stroke-width="1.8" fill="var(--surface)">
					<path d="M23 7h20l12 12v30a5 5 0 0 1-5 5H23a5 5 0 0 1-5-5V12a5 5 0 0 1 5-5Z"/>
					<path d="M43 7v9a3 3 0 0 0 3 3h9" fill="none"/>
					<path d="M36 43V26m-7 7 7-7 7 7" fill="none" stroke-width="2.5" stroke="var(--orange)" stroke-linecap="round"/>
				</g>
			</svg>
			<strong>{{ downloadUrl ? 'Try another file' : 'Drop an .eot file here' }}</strong>
			<span>or <u>browse files</u></span>
		</label>
		<p role="status" data-testid="status" :data-tone="tone">{{ status }}</p>
		<template v-if="downloadUrl">
			<textarea v-if="preview" v-model="sampleText" class="sample" :style="{ fontFamily }"
				rows="3" aria-label="Preview text" />
			<div class="results">
				<details>
					<summary>Font details</summary>
					<dl>
						<template v-for="[label, value] in rows" :key="label">
							<dt>{{ label }}</dt>
							<dd>{{ value }}</dd>
						</template>
					</dl>
				</details>
				<a :href="downloadUrl" :download="downloadName">Download .{{ downloadName.slice(-3) }}</a>
			</div>
		</template>
	</div>
</template>

<style scoped>
.live-demo { min-width: 0; }
.drop-zone {
	position: relative;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	cursor: pointer;
	gap: 4px;
	min-height: 224px;
	border-radius: 16px;
	border: 1.5px dashed color-mix(in srgb, var(--muted) 55%, transparent);
	background: var(--paper);
	transition: border-color .2s, background .2s;
}
.drop-zone > * { pointer-events: none; }
.drop-zone:hover, .dragging, .drop-zone:focus-within {
	background: var(--vp-c-brand-soft);
	border-color: var(--orange);
}
.drop-zone:has(:focus-visible) { outline: 3px solid var(--vp-c-brand-1); outline-offset: 4px; }
.drop-zone input {
	position: absolute;
	width: 1px;
	height: 1px;
	opacity: 0;
}
.drop-zone svg { margin-bottom: 8px; }
.front, .back { transform-origin: 50% 85%; transition: transform .36s; }
.back { transform: rotate(-13deg); }
.front { transform: rotate(7deg); }
@media (prefers-reduced-motion: no-preference) {
	.drop-zone:is(:hover, .dragging, :focus-within) .back { transform: rotate(-23deg); }
	.drop-zone:is(:hover, .dragging, :focus-within) .front { transform: rotate(12deg) translateY(-6px); }
}
.drop-zone strong { font-size: 19px; font-weight: 610; letter-spacing: -.035em; }
.drop-zone span { font-size: 15px; color: var(--muted); }
.drop-zone u { color: var(--ink); text-underline-offset: 4px; }
.compact { min-height: 88px; }
.compact svg { display: none; }
p:not(:empty) { margin-top: 14px; font-size: 14px; overflow-wrap: anywhere; }
p[data-tone='error'] { color: var(--vp-c-danger-1); }
.sample {
	width: 100%;
	padding: 14px 18px;
	margin: 14px 0;
	border-radius: 10px;
	font-size: 26px;
	line-height: 1.45;
	border: 1px solid var(--line);
	resize: vertical;
}
.results { position: relative; font-size: 14px; }
@media (max-width: 360px) {
	.results { font-size: 13px; }
}
summary { cursor: pointer; font-weight: 600; line-height: 44px; width: fit-content; }
dl {
	display: grid;
	grid-template-columns: minmax(min-content, 40%) 1fr;
	gap: 6px 12px;
	margin-top: 14px;
}
dt { color: var(--muted); }
dd { overflow-wrap: anywhere; }
.results a {
	position: absolute;
	top: 0;
	right: 0;
	background: var(--ink);
	color: var(--surface);
	border-radius: 8px;
	padding: 0 16px;
	line-height: 44px;
	font-weight: 600;
}
</style>
