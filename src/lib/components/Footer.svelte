<script lang="ts">
	import { site } from '$lib/data/site';
	import Logo from './Logo.svelte';
</script>

<footer class="footer">
	<div class="wrap">
		<div class="top">
			<div class="brand-block">
				<div class="lockup">
					<Logo size={40} />
					<p class="name">{site.name}</p>
				</div>
				<p class="tag">Companions for the inner weather.</p>
			</div>
			<nav aria-label="Footer">
				<a href="/#work">Work</a>
				<a href="/#studio">Studio</a>
				<a href="/privacy">Privacy</a>
				<a href={site.github} rel="noreferrer">GitHub</a>
				<a href={site.instagram} rel="noreferrer">Instagram</a>
				<a href={site.x} rel="noreferrer" aria-label="Gentleloop Labs on X">X</a>
				<a href="mailto:{site.email}">{site.email}</a>
			</nav>
		</div>
		<div class="legal">
			<p>
				Our apps are for personal reflection and self-tracking. They do not diagnose, treat,
				prevent, or cure any condition, and they are not a replacement for care from a qualified
				clinician.
			</p>
			<p class="copy">© {new Date().getFullYear()} {site.name}</p>
		</div>
	</div>
</footer>

<style>
	.footer {
		padding: 3rem 0 2.4rem;
		border-top: 1px solid rgb(50 56 67 / 8%);
		background: var(--pool);
	}

	.top {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		align-items: flex-start;
		gap: 1.75rem 2.5rem;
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

	.legal {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		align-items: flex-end;
		gap: 0.85rem 2rem;
		margin-top: 2rem;
		padding-top: 1.35rem;
		border-top: 1px solid rgb(50 56 67 / 8%);
		color: var(--fog);
		font-size: 0.86rem;
		line-height: 1.55;
	}

	.legal p:first-child {
		flex: 1 1 18rem;
		max-width: 42rem;
	}

	.copy {
		margin: 0;
		font-family: var(--font-mono);
		font-size: 0.72rem;
		letter-spacing: 0.04em;
		white-space: nowrap;
	}
</style>
