<section class="section manifesto" aria-labelledby="care-title">
	<div class="wrap">
		<p class="eyebrow">A quieter kind of company</p>
		<h2 id="care-title" class="section-title">
			Most software wants more of you. We would rather give you
			<span class="italic ink-pulse">a little room.</span>
		</h2>
		<div class="rooms">
			<p>Room to notice a thought without obeying it.</p>
			<p>Room to say one kind sentence to yourself.</p>
			<p>Room to begin the thing you have been circling.</p>
		</div>
		<p class="close">
			That is the work. Not more pressure. Not another score. Just a place to stay with yourself
			when the weather inside turns.
		</p>
	</div>
</section>

<style>
	.manifesto {
		border-block: 1px solid rgb(50 56 67 / 8%);
		background: linear-gradient(180deg, rgb(120 156 121 / 10%), rgb(244 246 243 / 0%));
	}

	.section-title {
		max-width: min(22ch, 100%);
	}

	.rooms {
		display: grid;
		gap: 1rem 1.5rem;
		margin-top: 2.4rem;
	}

	.rooms p {
		padding-top: 0.85rem;
		border-top: 1px solid rgb(77 110 78 / 22%);
		color: var(--fog);
		font-family: var(--font-display);
		font-size: clamp(1.2rem, 2.4vw, 1.55rem);
		font-style: italic;
		line-height: 1.35;
	}

	.close {
		max-width: 36rem;
		margin-top: 2.4rem;
		color: var(--fog);
		font-size: 1.08rem;
	}

	@media (min-width: 800px) {
		.rooms {
			grid-template-columns: repeat(3, minmax(0, 1fr));
		}
	}
</style>
