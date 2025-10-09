<script lang="ts">
	import { onMount, onDestroy } from 'svelte';
	import { goto } from '$app/navigation';
	import SpectrumMini from '$lib/components/SpectrumMini.svelte';

	type Preview = {
		url: string;
		startTime: number;
		durationMs: number;
	};

	type Song = {
		id: string;
		title: string;
		artist: string;
		bpm: number;
		length: string;
		diff: 1 | 2 | 3 | 4 | 5;
		preview: Preview;
	};

	const songs: Song[] = [
		{
			id: 'beethoven-virus',
			title: 'Beethoven Virus',
			artist: 'BanYa',
			bpm: 162,
			length: '7:22',
			diff: 3,
			preview: {
				url: 'src/lib/audio/beethoven_virus.mp3',
				startTime: 11,
				durationMs: 26000
			}
		},
		{
			id: 'rush-e',
			title: 'Rush E',
			artist: 'Sheet Music Boss',
			bpm: 200,
			length: '2:24',
			diff: 5,
			preview: {
				url: 'src/lib/audio/rush_e.mp3',
				startTime: 18.3,
				durationMs: 23500
			}
		}
	];

	let selected = 0;
	let audioEl: HTMLAudioElement;

	let fadeTimer: number | null = null;
	let stopTimer: number | null = null;

	// 오디오 스펙트럼
	let ac: AudioContext | null = null;
	let analyser: AnalyserNode | null = null;
	let src: MediaElementAudioSourceNode | null = null;
	let data: Uint8Array | null = null;

	onMount(() => {
		connect();
	});

	onMount(() => {
		autoPreview(songs[selected]);
	});

	onMount(() => {
		window.addEventListener('keydown', onKey);
	});
	onDestroy(() => window.removeEventListener('keydown', onKey));

	onDestroy(() => {
		try {
			src?.disconnect();
			analyser?.disconnect();
			ac?.close();
			src = null;
			analyser = null;
			ac = null;
		} catch {}
	});

	function select(i: number) {
		const select = (i + songs.length) % songs.length;
		if (select === selected) return;

		selected = select;
		autoPreview(songs[select]);
	}

	function startGame() {
		const s = songs[selected];
		console.log(`clicked ${s.id}`);
		// goto(`/songs/${s.id}`);
	}

	function stars(n: number) {
		return '★'.repeat(n) + '☆'.repeat(5 - n);
	}

	const onKey = (e: KeyboardEvent) => {
		if (e.key === 'ArrowDown') {
			select(selected + 1);
			e.preventDefault();
		} else if (e.key === 'ArrowUp') {
			select(selected - 1);
			e.preventDefault();
		} else if (e.key === 'Enter') {
			startGame();
		}
	};

	function clearTimers() {
		if (fadeTimer) {
			window.clearInterval(fadeTimer);
			fadeTimer = null;
		}
		if (stopTimer) {
			window.clearTimeout(stopTimer);
			stopTimer = null;
		}
	}

	function fadeTo(target: number, durMs: number): Promise<void> {
		return new Promise((res) => {
			if (!audioEl) return res();
			const start = audioEl.volume;
			const delta = target - start;
			const steps = Math.max(1, Math.floor(durMs / 16));
			let n = 0;
			if (fadeTimer) window.clearInterval(fadeTimer);
			fadeTimer = window.setInterval(() => {
				if (!audioEl) return res();
				n++;
				audioEl.volume = Math.min(1, Math.max(0, start + (delta * n) / steps));
				if (n >= steps) {
					if (fadeTimer) {
						window.clearInterval(fadeTimer);
						fadeTimer = null;
					}
					res();
				}
			}, 16);
		});
	}

	async function autoPreview(song: Song) {
		if (!audioEl || !song) return;
		clearTimers();

		// 이전 재생 페이드아웃
		await fadeTo(0, 150); // 150ms
		audioEl.pause();

		// 새 소스 셋업
		audioEl.src = song.preview.url;
		audioEl.currentTime = song.preview.startTime;
		audioEl.volume = 0;
		try {
			await audioEl.play();
		} catch {
			return;
		}

		// 페이드인
		await fadeTo(1, 1000);

		stopTimer = setTimeout(async () => {
			await fadeTo(0, 3000).then(() => audioEl.pause());
			autoPreview(song);
		}, song.preview.durationMs);
	}

	// audio spectrum
	function connect() {
		if (!audioEl) return;

		let gain: GainNode | null = null;

		ac = new (window.AudioContext || (window as any).webkitAudioContext)();
		src = ac.createMediaElementSource(audioEl);

		analyser = ac.createAnalyser();
		analyser.fftSize = 256;
		analyser.smoothingTimeConstant = 0.8;

		data = new Uint8Array(analyser.frequencyBinCount);
		gain = ac.createGain();

		src.connect(analyser);
		analyser.connect(gain);
		gain.connect(ac.destination);
	}
</script>

<svelte:head>
	<title>Stellar Beat · Select Music</title>
</svelte:head>

<div class="wrap">
	<h1>SELECT MUSIC</h1>

	<div class="list">
		{#each songs as s, i}
			<button
				class="card {i === selected ? 'selected' : ''}"
				on:click={() => select(i)}
				on:dblclick={startGame}
				aria-current={i === selected}
			>
				<div class="top">
					<div class="title">{s.title}</div>
					<div class="stars" aria-label={`difficulty ${s.diff}`}>{stars(s.diff)}</div>
				</div>
				<div class="meta">
					<div>
						<span>🎵 BPM {s.bpm}</span>
						<span>Length {s.length}</span>
					</div>

					{#if i === selected && analyser && data}
						<SpectrumMini {analyser} {data} />
					{/if}
				</div>
			</button>
		{/each}
	</div>

	<div class="actions">
		<button class="back" on:click={() => goto('/')}>BACK</button>
		<button class="start" on:click={startGame}>START GAME</button>
	</div>

	<audio bind:this={audioEl} preload="auto" hidden></audio>
</div>

<style>
	:global(body) {
		margin: 0;
		font-family:
			ui-sans-serif,
			system-ui,
			-apple-system,
			'Segoe UI',
			Roboto,
			'Helvetica Neue',
			Arial;
		background: radial-gradient(1200px 800px at 20% 20%, #0a0f2f, #050622 70%) fixed;
		color: #dfe7ff;
	}
	.wrap {
		min-height: 100vh;
		padding: 56px 20px 32px;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 24px;
		position: relative;
	}
	h1 {
		letter-spacing: 1px;
		color: #8bb9ff;
		text-shadow: 0 0 18px rgba(96, 179, 255, 0.35);
		margin: 0 0 4px;
	}
	.list {
		width: min(720px, 92vw);
		display: flex;
		flex-direction: column;
		gap: 14px;
	}
	.card {
		width: 100%;
		text-align: left;
		border: 1px solid rgba(141, 178, 255, 0.18);
		background: rgba(255, 255, 255, 0.03);
		border-radius: 16px;
		padding: 16px 18px;
		cursor: pointer;
		outline: none;
		transition:
			transform 0.15s ease,
			background 0.2s ease,
			box-shadow 0.2s ease;
	}
	.card:hover {
		background: rgba(255, 255, 255, 0.06);
	}
	.card.selected {
		transform: scale(1.02);
		box-shadow:
			0 0 0 2px rgba(123, 196, 255, 0.35),
			0 10px 40px rgba(0, 0, 0, 0.35);
		background: rgba(40, 70, 120, 0.16);
	}
	.top {
		display: flex;
		justify-content: space-between;
		align-items: center;
		gap: 16px;
	}
	.title {
		font-weight: 700;
		font-size: 1.05rem;
		color: #e9f1ff;
	}
	.stars {
		color: #ffd76a;
		font-weight: 700;
		letter-spacing: 1px;
	}
	.meta {
		display: flex;
		justify-content: space-between;
		align-items: end;
		gap: 16px;
		margin-top: 6px;

		opacity: 0.85;
		font-size: 0.92rem;
	}
	.actions {
		display: flex;
		gap: 12px;
		margin-top: 8px;
	}
	.back,
	.start {
		border: none;
		border-radius: 12px;
		padding: 12px 22px;
		font-weight: 700;
		cursor: pointer;
	}
	.back {
		background: #1d274a;
		color: #bcd1ff;
	}
	.back:hover {
		filter: brightness(1.1);
	}
	.start {
		background: linear-gradient(90deg, #ff2d95, #6a5af9);
		color: white;
		box-shadow: 0 8px 24px rgba(120, 80, 255, 0.35);
	}
	.start:hover {
		transform: translateY(-1px);
	}
</style>
