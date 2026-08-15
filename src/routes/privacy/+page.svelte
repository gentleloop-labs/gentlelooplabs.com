<script lang="ts">
	import Seo from '$lib/components/Seo.svelte';
	import { site } from '$lib/data/site';
</script>

<Seo
	title="Privacy — {site.name}"
	description="How Gentleloop Labs treats information on this website."
	path="/privacy"
/>

<article class="wrap legal">
	<p class="eyebrow">A short note</p>
	<h1>Privacy</h1>
	<p class="lede">
		This page is for the studio website. Each app keeps its own, more specific policy.
	</p>

	<section>
		<h2>This website</h2>
		<p>
			gentlelooplabs.com is a static studio site. It does not ask you to create an account, and it
			does not collect a profile about you. If you write to
			<a href="mailto:{site.email}">{site.email}</a>, we keep that correspondence so we can reply.
		</p>
	</section>

	<section>
		<h2>The apps</h2>
		<p>
			The companions we make are designed to stay with you. Journal notes, check-ins, and the
			private weather of a day belong on the device when we can keep them there. Product-specific
			details live on each app’s own site.
		</p>
	</section>

	<section>
		<h2>Questions</h2>
		<p>
			If something here is unclear, write to
			<a href="mailto:{site.email}">{site.email}</a>.
		</p>
	</section>
</article>

<style>
	.legal {
		padding-block: clamp(3rem, 8vw, 5.5rem) var(--section);
		max-width: 42rem;
	}

	h1 {
		margin-bottom: 1rem;
		font-size: clamp(2.4rem, 6vw, 3.8rem);
	}

	section {
		margin-top: 2.2rem;
	}

	h2 {
		margin-bottom: 0.55rem;
		font-size: 1.55rem;
	}

	p {
		color: var(--fog);
	}

	a {
		color: var(--loop);
	}
</style>
