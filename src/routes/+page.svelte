<script lang="ts">
	//   import { onMount } from "svelte";
	import { goto } from '$app/navigation';

	function startGame() {
		goto('/songs'); // 이동할 경로
	}
</script>

<svelte:head>
	<title>Stellar Beat</title>
</svelte:head>

<div class="container">
	<h1>Stellar Beat</h1>

	<p>Rhythm in the Falling Stars!</p>

	<button class="start-btn" on:click={startGame}>START</button>
</div>

<style>
	.container {
		height: 100vh;
		width: 100vw;
		overflow: hidden;
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		color: white;
	}

	h1 {
		font-size: 3rem;
		font-weight: 800;
		background: linear-gradient(90deg, #ff2d95, #6a5af9);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
	}

	.start-btn {
		z-index: 1;
		margin-top: 2rem;
		padding: 1rem 2.5rem;
		font-size: 1.2rem;
		border: none;
		border-radius: 10px;
		background: linear-gradient(90deg, #ff2d95, #6a5af9);
		color: white;
		cursor: pointer;
		transition: transform 0.2s ease;
	}

	.start-btn:hover {
		transform: scale(1.05);
	}
</style>
