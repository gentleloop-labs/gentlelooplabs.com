<section class="hero wrap" aria-labelledby="hero-title">
	<div class="copy">
		<p class="eyebrow">A studio for the inner weather</p>
		<h1 id="hero-title">
			For the loops<br />
			<span class="italic ink-loop">that live in us.</span>
		</h1>
		<p class="lede">
			We make mobile companions for mental health: the thought that returns, the morning that needs
			a light, the places you do not want to lose.
		</p>
		<p class="aside">Small tools. Soft company. Yours to keep private.</p>
		<a class="see" href="#work">See the work</a>
	</div>
	<div class="visual" aria-hidden="true">
		<img class="mark" src="/logo.png" alt="" width="979" height="1006" />
	</div>
</section>

<style>
	.hero {
		display: grid;
		gap: 1.5rem 3rem;
		align-items: end;
		padding-top: clamp(3rem, 8vw, 6.5rem);
		padding-bottom: clamp(3rem, 8vw, 5.5rem);
	}

	.hero > * {
		min-width: 0;
	}

	.copy {
		max-width: 36rem;
	}

	h1 {
		margin: 0 0 1.25rem;
		font-size: clamp(2.7rem, 8vw, 5.6rem);
		font-weight: 500;
		line-height: 0.96;
	}

	.aside {
		margin: 1.15rem 0 1.7rem;
		color: var(--leaf-ink);
		font-family: var(--font-display);
		font-size: 1.15rem;
		font-style: italic;
	}

	.see {
		display: inline-flex;
		align-items: center;
		gap: 0.55rem;
		color: var(--moon);
		font-size: 0.98rem;
		text-decoration: none;
		border-bottom: 1px solid rgb(77 110 78 / 45%);
		padding-bottom: 0.12rem;
	}

	.see::after {
		content: '→';
		color: var(--loop);
		transition: transform 220ms var(--ease);
	}

	.see:hover::after {
		transform: translateX(4px);
	}

	.visual {
		display: grid;
		place-items: center;
		width: min(100%, 26rem);
		max-width: 100%;
		margin-inline: auto;
		padding: 1rem;
	}

	.mark {
		width: min(100%, 22rem);
		height: auto;
	}

	@media (min-width: 900px) {
		.hero {
			grid-template-columns: minmax(0, 1fr) minmax(0, 0.9fr);
			align-items: center;
		}

		.visual {
			width: 100%;
		}
	}
</style>
