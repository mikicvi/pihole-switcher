<script lang="ts">
	import { page } from '$app/state';

	const tabs = [
		{ href: '/', label: 'Dashboard', testid: 'nav-dashboard' },
		{ href: '/filterlist', label: 'Filter list', testid: 'nav-filterlist' }
	];

	function isActive(href: string) {
		if (href === '/') return page.url.pathname === '/';
		return page.url.pathname.startsWith(href);
	}
</script>

<div role="tablist" aria-label="Primary" class="flex items-center gap-1 max-[20rem]:basis-full max-[20rem]:justify-center">
	{#each tabs as tab}
		<a
			href={tab.href}
			role="tab"
			aria-selected={isActive(tab.href)}
			data-testid={tab.testid}
			class="nav-link whitespace-nowrap rounded-md py-1.5 text-sm font-medium transition-colors focus-visible:outline focus-visible:outline-2 focus-visible:outline-[var(--accent)]"
			class:nav-link-active={isActive(tab.href)}
			style={
				isActive(tab.href)
					? 'background: var(--accent-soft); color: var(--accent-ink);'
					: 'color: var(--text-muted); background: transparent;'
			}
		>
				{tab.label}
		</a>
	{/each}
</div>

<style>
	/*
	 * Invisible hit-slop: the tab's hit area grows to a 2.75rem-tall band centred
	 * on the link (WCAG 2.5.8) without any visual size change — the pill and
	 * focus ring keep their current dimensions, the pseudo-element is
	 * transparent. (::after is reserved for this; the underline uses ::before.)
	 */
	.nav-link {
		--nav-inset: 0.75rem;
		position: relative;
		padding-inline: var(--nav-inset);
	}
	.nav-link::after {
		content: '';
		position: absolute;
		left: 0;
		right: 0;
		top: 50%;
		height: 2.75rem;
		transform: translateY(-50%);
	}
	/* The underline follows the link padding at each breakpoint. */
	@media (width < 35rem) {
		.nav-link {
			--nav-inset: 0.625rem;
		}
	}
	@media (width < 26.25rem) {
		.nav-link {
			--nav-inset: 0.5rem;
		}
	}
	.nav-link::before {
		content: '';
		position: absolute;
		left: var(--nav-inset);
		right: var(--nav-inset);
		bottom: 0.1875rem;
		height: 0.125rem;
		border-radius: 0.0625rem;
		background: var(--accent-ink);
		transform: scaleX(0);
		transform-origin: left center;
		transition: transform 0.3s var(--spring);
	}
	.nav-link-active::before {
		transform: scaleX(1);
	}
	.nav-link-active {
		border: 0.0625rem solid color-mix(in srgb, var(--accent) 32%, transparent);
		box-shadow: var(--shadow-1);
	}
	@media (hover: hover) {
		.nav-link:not(.nav-link-active):hover {
			color: var(--text);
			background: color-mix(in srgb, var(--surface-2) 55%, transparent);
		}
	}
</style>
