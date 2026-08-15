<script lang="ts">
	import { site } from '$lib/data/site';
	import Logo from './Logo.svelte';
</script>

<footer class="footer">
	<div class="wrap inner">
		<div class="brand-block">
			<div class="lockup">
				<Logo size={32} />
				<p class="name">{site.name}</p>
			</div>
			<p class="tag">Companions for the inner weather.</p>
		</div>
		<nav aria-label="Footer">
			<a href="/#work">Work</a>
			<a href="/#studio">Studio</a>
			<a href="/privacy">Privacy</a>
			<a href={site.github} rel="noreferrer">GitHub</a>
			<a href="mailto:{site.email}">{site.email}</a>
		</nav>
	</div>
	<div class="wrap note">
		<p>
			Our apps are for personal reflection and self-tracking. They do not diagnose, treat, prevent,
			or cure any condition, and they are not a replacement for care from a qualified clinician.
		</p>
		<p class="copy">© {new Date().getFullYear()} {site.name}</p>
	</div>
</footer>

<style>
	.footer {
		padding: 3rem 0 2.4rem;
		border-top: 1px solid rgb(232 238 233 / 7%);
		background: rgb(10 14 17 / 45%);
	}

	.inner {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		gap: 1.75rem 2.5rem;
		margin-bottom: 2rem;
	}

	.lockup {
		display: flex;
		align-items: center;
		gap: 0.65rem;
	}

	.name {
		font-family: var(--font-display);
		font-size: 1.2rem;
		letter-spacing: -0.02em;
	}

	.tag {
		margin-top: 0.55rem;
		color: var(--fog);
	}

	nav {
		display: flex;
		flex-wrap: wrap;
		align-content: flex-start;
		gap: 0.55rem 1.2rem;
	}

	nav a {
		color: var(--fog);
		text-decoration: none;
		overflow-wrap: anywhere;
	}

	nav a:hover {
		color: var(--moon);
	}

	.note {
		color: var(--fog);
		font-size: 0.86rem;
		line-height: 1.55;
		max-width: 46rem;
	}

	.copy {
		margin-top: 0.85rem;
		font-family: var(--font-mono);
		font-size: 0.72rem;
		letter-spacing: 0.04em;
	}
</style>
