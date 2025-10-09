<script lang="ts">
	import { onMount, onDestroy } from 'svelte';

	export let analyser: AnalyserNode | null = null;
	export let data: Uint8Array | null = null;

	let canvas: HTMLCanvasElement | null = null;
	let ctx: CanvasRenderingContext2D | null = null;
	let raf = 0;

	function resize() {
		if (!canvas || !ctx) return;
		const dpr = window.devicePixelRatio || 1;
		const w = 80,
			h = 36;
		canvas.width = w * dpr;
		canvas.height = h * dpr;
		canvas.style.width = w + 'px';
		canvas.style.height = h + 'px';
		ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
	}

	function draw() {
		if (!ctx || !analyser || !data || !canvas) return;

		analyser.getByteFrequencyData(data as unknown as Uint8Array<ArrayBuffer>);

		const dpr = window.devicePixelRatio || 1;
		const w = canvas.width / dpr;
		const h = canvas.height / dpr;
		ctx.clearRect(0, 0, w, h);

		const bars = 20;
		const step = Math.max(1, Math.floor(data.length / bars));

		for (let i = 0; i < bars; i++) {
			const v = data[i * step] / 255;
			const bw = (w / bars) * 0.6;
			const x = i * (w / bars) + (w / bars - bw) / 2;
			const bh = Math.max(2, v * h);
			const y = h - bh;
			ctx.globalAlpha = 0.95;
			ctx.fillStyle = '#9AD2FF';
			ctx.fillRect(x, y, bw, bh);
		}
		raf = requestAnimationFrame(draw);
	}

	onMount(() => {
		if (!canvas) return;

		ctx = canvas.getContext('2d');

		resize();
		draw();
	});
</script>

<div class="mini">
	<canvas bind:this={canvas}></canvas>
</div>

<style>
	.mini {
		display: flex;
		justify-content: center;
		width: 88px;
		height: 40px;

		border-radius: 10px;
		backdrop-filter: blur(4px);
		display: inline-flex;
		align-items: center;
	}
</style>
