<script lang="ts">
	import { spring } from 'svelte/motion';

	let {
		blocking,
		adminUrl = null,
		pauseRemaining = null,
		pauseTotal = null
	}: {
		blocking: boolean | null;
		adminUrl?: string | null;
		/** Seconds left in the pause (null when not paused). */
		pauseRemaining?: number | null;
		/** Total pause duration in seconds (for the ring fraction). */
		pauseTotal?: number | null;
	} = $props();

	const reduceMotion = $state(
		typeof window !== 'undefined' && typeof window.matchMedia === 'function'
			? window.matchMedia('(prefers-reduced-motion: reduce)')
			: { matches: false }
	);

	const paused = $derived(
		blocking === false && pauseRemaining !== null && pauseRemaining > 0
	);
	/** Fraction of the pause still remaining (1 → full ring, 0 → empty). */
	const ringFraction = $derived(
		pauseRemaining !== null &&
			pauseTotal !== null &&
			pauseTotal > 0 &&
			pauseRemaining > 0
			? Math.min(1, Math.max(0, pauseRemaining / pauseTotal))
			: 0
	);

	const word = $derived(blocking === null ? '…' : blocking ? 'Active' : 'Paused');
	const wordColor = $derived(
		blocking === null ? 'var(--text-muted)' : blocking ? 'var(--good-ink)' : 'var(--warn-ink)'
	);

	/**
	 * Spring "pop" when the state flips: the dot briefly scales up and eases
	 * back with overshoot. Driven by svelte/motion's spring (rAF-based) so it
	 * needs no transition helpers; disabled entirely under reduced motion.
	 */
	const pop = spring(0.18);
	let dotScale = $derived(reduceMotion.matches ? 1 : pop);
	$effect(() => {
		const _key = blocking; // read so the effect re-runs whenever the state changes
		if (reduceMotion.matches) return;
		pop.set(1.4);
		const t = setTimeout(() => pop.set(1), 90);
		return () => clearTimeout(t);
	});

	function openAdmin(e: MouseEvent) {
		if (adminUrl) {
			e.preventDefault();
			window.open(adminUrl, '_blank', 'noreferrer');
		}
	}
</script>

{#if adminUrl}
	<a
		href={adminUrl}
		target="_blank"
		rel="noreferrer"
		onclick={openAdmin}
		data-testid="status-pill"
		class="status-pill"
		title="Open Pi-hole admin"
	>
		{#if paused}
			<span
				class="pill-ring"
				aria-hidden="true"
				style="background: conic-gradient(var(--warn-ink) {ringFraction * 360}deg, transparent 0deg);"
			></span>
		{/if}
		<span
			class="pill-dot"
			class:dot-active={blocking === true}
			class:dot-paused={blocking === false}
			style="transform: scale({dotScale});"
			aria-hidden="true"
		></span>
		<span class="pill-word" style="color: {wordColor};">{word}</span>
	</a>
{:else}
	<span data-testid="status-pill" class="status-pill">
		{#if paused}
			<span
				class="pill-ring"
				aria-hidden="true"
				style="background: conic-gradient(var(--warn-ink) {ringFraction * 360}deg, transparent 0deg);"
			></span>
		{/if}
		<span
			class="pill-dot"
			class:dot-active={blocking === true}
			class:dot-paused={blocking === false}
			style="transform: scale({dotScale});"
			aria-hidden="true"
		></span>
		<span class="pill-word" style="color: {wordColor};">{word}</span>
	</span>
{/if}

<style>
	.status-pill {
		position: relative;
		display: inline-flex;
		align-items: center;
		gap: 0.4375rem;
		padding: 0.3125rem 0.75rem 0.3125rem 0.5625rem;
		border-radius: 100rem;
		border: 0.0625rem solid var(--border);
		/* Glass: translucent surface + blur so header content ghosts through. */
		background: var(--glass);
		backdrop-filter: blur(0.625rem);
		-webkit-backdrop-filter: blur(0.625rem);
		box-shadow: var(--shadow-1), var(--hairline);
		font-size: 0.75rem;
		font-weight: 600;
		letter-spacing: 0.03em;
		font-variant-numeric: tabular-nums;
		transition:
			border-color 0.15s ease,
			box-shadow 0.15s ease;
	}
	@media (hover: hover) {
		.status-pill:hover {
			border-color: color-mix(in srgb, var(--accent) 55%, transparent);
			box-shadow: var(--shadow-2), var(--hairline);
		}
	}
	a.status-pill:focus-visible {
		outline: 0.125rem solid var(--accent);
		outline-offset: 0.0625rem;
	}
	.pill-dot {
		position: absolute;
		left: 0.5625rem;
		width: 0.5rem;
		height: 0.5rem;
		border-radius: 50%;
		background: var(--text-muted);
		transition:
			background-color 0.2s ease,
			box-shadow 0.2s ease;
	}
	.pill-dot.dot-active {
		/* Ink, not the vivid accent: --good on the pill's own wash is 2.6:1,
		   under even the 3:1 bar for a graphic. */
		background: var(--good-ink);
		/* Real glow: a spread ring in the state color, not just a fill. */
		box-shadow: 0 0 0 0.1875rem var(--glow-good);
	}
	.pill-dot.dot-paused {
		background: var(--warn-ink);
		box-shadow: 0 0 0 0.1875rem var(--glow-warn);
	}
	/* Slow breathing halo behind the active dot. */
	.pill-dot.dot-active::after {
		content: '';
		position: absolute;
		inset: -0.25rem;
		border-radius: 50%;
		background: var(--good);
		opacity: 0;
		animation: pill-breathe 3.2s ease-in-out infinite;
	}
	.pill-ring {
		position: absolute;
		left: 0.375rem;
		width: 0.875rem;
		height: 0.875rem;
		border-radius: 50%;
		/* Keep only the outer edge of the ring. */
		-webkit-mask: radial-gradient(farthest-side, transparent calc(100% - 0.15625rem), #000 calc(100% - 0.125rem));
		mask: radial-gradient(farthest-side, transparent calc(100% - 0.15625rem), #000 calc(100% - 0.125rem));
	}
	.pill-word {
		/* Leave room for the dot to grow during its spring animation. */
		padding-left: 0.875rem;
	}
	@keyframes pill-breathe {
		0%,
		100% {
			opacity: 0;
			transform: scale(0.7);
		}
		50% {
			opacity: 0.45;
			transform: scale(1.5);
		}
	}
</style>
