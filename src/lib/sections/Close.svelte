<script lang="ts">
	import { site } from '$lib/data/site';
</script>

<section class="section closing" aria-labelledby="close-title">
	<div class="wrap grid">
		<h2 id="close-title">If you are in it, <span class="italic ink-loop">we see you.</span></h2>
		<div class="copy">
			<p class="lede">
				We are a small studio building for the days that loop. If something here belongs in your
				pocket, it is already yours to keep quietly.
			</p>
			<a class="mail" href="mailto:{site.email}">{site.email}</a>
		</div>
	</div>
</section>

<style>
	.closing {
		padding-top: 0;
	}

	.grid {
		display: grid;
		gap: 1.4rem 5rem;
	}

	h2 {
		margin: 0;
		font-size: clamp(2.4rem, 6vw, 4.4rem);
	}

	.copy {
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		justify-content: flex-end;
	}

	.mail {
		display: inline-block;
		margin-top: 1.4rem;
		color: var(--moon);
		font-family: var(--font-mono);
		font-size: 0.95rem;
		letter-spacing: 0.02em;
		text-decoration: none;
		border-bottom: 1px solid rgb(77 110 78 / 45%);
		padding-bottom: 0.12rem;
	}

	.mail:hover {
		color: var(--loop);
	}

	@media (min-width: 800px) {
		.grid {
			grid-template-columns: minmax(0, 1.15fr) minmax(0, 0.85fr);
			align-items: end;
		}
	}
</style>
