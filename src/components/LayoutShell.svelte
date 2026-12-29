<script lang="ts">
	import type { Snippet } from 'svelte';
	import ThemeToggle from './ThemeToggle.svelte';
	import StatusPill from './StatusPill.svelte';
	import NavTabs from './NavTabs.svelte';

	interface Props {
		data: { adminUrl: string | null };
		blocking: boolean | null;
		pauseRemaining?: number | null;
		pauseTotal?: number | null;
		/** Desktop two-column dashboard widens the shell at 64rem. */
		wide?: boolean;
		children: Snippet;
	}

	let {
		data,
		blocking,
		pauseRemaining = null,
		pauseTotal = null,
		wide = false,
		children
	}: Props = $props();

	const widthClass = $derived(
		wide ? 'max-w-[45rem] lg:max-w-[68.75rem]' : 'max-w-[45rem]'
	);
</script>

<div class="min-h-screen flex flex-col">
	<header
		class="shell-header sticky top-0 z-20 h-[var(--header-h)] border-b backdrop-blur-md"
		style="background: color-mix(in srgb, var(--bg) 80%, transparent); border-color: var(--border);"
	>
		<!-- Hide the wordmark and logo in stages as the available space shrinks.
		     On very narrow screens the tabs take the first row. -->
		<div
			class="mx-auto flex h-full {widthClass} items-center gap-3 px-4
				max-[35rem]:gap-2 max-[35rem]:px-3 max-[26.25rem]:gap-1.5 max-[26.25rem]:px-2.5
				max-[23.5rem]:gap-1 max-[20rem]:flex-wrap max-[20rem]:justify-center max-[20rem]:gap-y-0"
		>
			<span
				class="logo-plate grid h-10 w-10 shrink-0 place-items-center rounded-xl max-[23.5rem]:hidden"
				style="background: var(--surface-2);"
			>
				<img src="/pihole.png" alt="Pi-hole logo" class="h-8 w-8" />
			</span>
			<span
				class="wordmark hidden whitespace-nowrap text-base font-semibold tracking-tight min-[35rem]:inline"
			>
				<span style="color: var(--text);">pihole</span><span
					style="color: var(--text-muted);"
				>-switcher</span>
			</span>
			<span class="flex-1 max-[20rem]:hidden"></span>
			<NavTabs />
			<StatusPill
				blocking={blocking}
				adminUrl={data.adminUrl}
				pauseRemaining={pauseRemaining}
				pauseTotal={pauseTotal}
			/>
			<ThemeToggle />
		</div>
	</header>

	<main class="mx-auto w-full {widthClass} flex-1 px-4 pt-6" style="padding-bottom: calc(1.5rem + env(safe-area-inset-bottom));">
		{@render children()}
	</main>

	<footer
		class="shell-footer mx-auto w-full {widthClass} px-4 pt-3 text-center text-xs"
		style="color: var(--text-muted); padding-bottom: calc(0.75rem + env(safe-area-inset-bottom));"
	>
		Local/LAN only · FTL API proxied server-side
	</footer>
</div>

<style>
	/*
	 * Header depth. The 1px border-b is the static fallback (Safari has no
	 * scroll-linked animations); where `animation-timeline: scroll()` exists,
	 * a hairline gradient + --shadow-1 fade in over the first 1.5rem of scroll.
	 * Opacity-only, so the compositor does the work — no scroll listener, no
	 * rAF, nothing to cost a Raspberry Pi.
	 */
	.shell-header::after {
		content: '';
		position: absolute;
		left: 0;
		right: 0;
		bottom: -0.0625rem;
		height: 0.0625rem;
		background: linear-gradient(
			90deg,
			transparent,
			color-mix(in srgb, var(--text) 16%, transparent) 22%,
			color-mix(in srgb, var(--text) 16%, transparent) 78%,
			transparent
		);
		box-shadow: var(--shadow-1);
		opacity: 0;
		pointer-events: none;
	}
	@supports (animation-timeline: scroll()) {
		.shell-header::after {
			animation: header-hairline 1ms linear both;
			animation-timeline: scroll(root);
			animation-range: 0 1.5rem;
		}
	}
	@keyframes header-hairline {
		from {
			opacity: 0;
		}
		to {
			opacity: 1;
		}
	}

	/* Logo plate: the icon sits on a raised tile so it reads as an object,
	   not a sticker on the glass. */
	.logo-plate {
		box-shadow: var(--shadow-1), var(--hairline);
	}

	.wordmark {
		font-variant-numeric: tabular-nums;
	}

	.shell-footer {
		border-top: 0.0625rem solid color-mix(in srgb, var(--border) 70%, transparent);
	}
</style>
