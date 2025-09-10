<script lang="ts">
	import '../app.css';

	let { children } = $props();

	interface Meteor {
		x: number;
		delay: number;
		duration: number;
	}
	let meteors: Array<Meteor> = Array.from({ length: 10 }, () => ({
		x: Math.random() * 100,
		delay: Math.random() * 3,
		duration: 2 + Math.random() * 2
	}));

	interface Star {
		x: number;
		y: number;
		size: number;
		delay: number;
		duration: number;
		blur?: number;
	}
	let stars: Array<Star> = Array.from({ length: 60 }, () => ({
		x: Math.random() * 100,
		y: Math.random() * 100,
		size: 1 + Math.random() * 2.5,
		delay: Math.random() * 5,
		duration: 2 + Math.random() * 4,
		blur: Math.random() < 0.3 ? 1 + Math.random() * 2 : 0
	}));
</script>

<div class="app">
	<main>
		{#each stars as s (s)}
			<div
				class="star"
				style="
		left: {s.x}vw;
		top: {s.y}vh;
		width: {s.size}px;
		height: {s.size}px;
		filter: blur({s.blur}px);
		animation-delay: {s.delay}s;
		animation-duration: {s.duration}s;
	"
			></div>
		{/each}

		{#each meteors as m (m)}
			<div
				class="meteor"
				style="
        left: {m.x}%;
        animation-delay: {m.delay}s;
        animation-duration: {m.duration}s;
      "
			></div>
		{/each}

		{@render children()}
	</main>
</div>

<style>
	.app {
		display: flex;
		flex-direction: column;
		min-height: 100vh;
	}

	main {
		flex: 1;
		display: flex;
		justify-content: center;
		width: 100vw;
		background: linear-gradient(135deg, #0b0f2f, #1a103f);
		box-sizing: border-box;
	}

	.meteor {
		position: absolute;
		top: -100px;
		width: 3px;
		height: 80px;
		background: linear-gradient(to top, cyan, transparent);
		opacity: 0.8;
		animation-name: fall-diagonal;
		animation-timing-function: linear;
		animation-iteration-count: infinite;
	}

	@keyframes fall-diagonal {
		from {
			transform: translate(var(--startX, 20vw), -100px) rotate(40deg);
			opacity: 0.6;
		}
		to {
			transform: translate(var(--endX, -30vw), 100vh) rotate(30deg);
			opacity: 0.2;
		}
	}

	.star {
		position: absolute;
		background: radial-gradient(circle, white 0 40%, transparent 70%);
		opacity: 0.2;
		width: 4px;
		height: 4px;

		/* 별 모양 */
		clip-path: polygon(
			50% 0%,
			61% 35%,
			98% 35%,
			68% 57%,
			79% 91%,
			50% 70%,
			21% 91%,
			32% 57%,
			2% 35%,
			39% 35%
		);
		animation: twinkle var(--duration, 3s) ease-in-out infinite;
		animation-delay: var(--delay, 0s);
		filter: drop-shadow(0 0 2px cyan);
	}

	@keyframes twinkle {
		0%,
		100% {
			opacity: 0.2;
			transform: scale(2);
		}
		50% {
			opacity: 1;
			transform: scale(2.6);
		}
	}
</style>
