<script lang="ts">
	import { site } from '$lib/data/site';
	import Logo from './Logo.svelte';

	let { home = true }: { home?: boolean } = $props();
</script>

<header class="nav">
	<div class="wrap bar">
		<a class="brand" href="/" aria-label={site.name}>
			<Logo size={42} />
			<span class="wordmark">
				{site.shortName}<span class="labs"> Labs</span>
			</span>
		</a>
		<nav aria-label="Primary">
			<a href={home ? '#work' : '/#work'}>Work</a>
			<a href={home ? '#studio' : '/#studio'}>Studio</a>
		</nav>
	</div>
</header>

<style>
	.nav {
		position: sticky;
		top: 0;
		z-index: 40;
		backdrop-filter: blur(16px);
		-webkit-backdrop-filter: blur(16px);
		background: rgb(244 246 243 / 84%);
		border-bottom: 1px solid rgb(50 56 67 / 8%);
	}

	.bar {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		min-height: 4.25rem;
	}

	.bar > * {
		min-width: 0;
	}

	.brand {
		display: flex;
		align-items: center;
		gap: 0.7rem;
		min-width: 0;
		text-decoration: none;
	}

	.wordmark {
		overflow: hidden;
		color: var(--moon);
		font-family: var(--font-display);
		font-size: 1.12rem;
		font-weight: 500;
		letter-spacing: -0.02em;
		text-overflow: ellipsis;
		white-space: nowrap;
	}

	@media (max-width: 520px) {
		.labs {
			display: none;
		}
	}

	nav {
		display: flex;
		align-items: center;
		gap: clamp(0.9rem, 3vw, 1.6rem);
		flex-shrink: 0;
	}

	nav a {
		color: var(--fog);
		font-size: 0.95rem;
		text-decoration: none;
	}

	nav a:hover {
		color: var(--moon);
	}

	@media (max-width: 420px) {
		.wordmark {
			font-size: 1.02rem;
		}
	}
</style>
