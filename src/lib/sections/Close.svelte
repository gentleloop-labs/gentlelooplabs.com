<script lang="ts">
	import { site } from '$lib/data/site';
</script>

<section class="section close" aria-labelledby="close-title">
	<div class="wrap">
		<h2 id="close-title">If you are in it, <span class="italic ink-loop">we see you.</span></h2>
		<p class="lede">
			We are a small studio building for the days that loop. If something here belongs in your
			pocket, it is already yours to keep quietly.
		</p>
		<a class="mail" href="mailto:{site.email}">{site.email}</a>
	</div>
</section>

<style>
	.close {
		padding-top: 0;
	}

	h2 {
		max-width: 16ch;
		margin-bottom: 1.2rem;
		font-size: clamp(2.4rem, 6vw, 4.4rem);
	}

	.mail {
		display: inline-block;
		margin-top: 1.6rem;
		color: var(--moon);
		font-family: var(--font-mono);
		font-size: 0.95rem;
		letter-spacing: 0.02em;
		text-decoration: none;
		border-bottom: 1px solid rgb(127 186 166 / 45%);
		padding-bottom: 0.12rem;
	}

	.mail:hover {
		color: var(--loop);
	}
</style>
