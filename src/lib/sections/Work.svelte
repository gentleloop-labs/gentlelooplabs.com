<script lang="ts">
	import { glowe, patterns } from '$lib/data/site';
</script>

<section class="section" id="work" aria-labelledby="work-title">
	<div class="wrap intro">
		<p class="eyebrow">What we are making</p>
		<h2 id="work-title" class="section-title">Three rooms in the same house.</h2>
		<p class="lede">
			Each app is a different hour of the same care. Two are already in your pocket. Another is
			still arriving.
		</p>
	</div>

	<div class="wrap rooms">
		<article class="room room-patterns">
			<div class="sky" aria-hidden="true">
				<img class="mark mark-tile" src="/work/patterns.png" alt="" width="1024" height="1024" />
			</div>
			<div class="body">
				<p class="kicker">The thought that returns</p>
				<h3>Patterns</h3>
				<p>
					A private companion for the loops of OCD. A quiet place to journal, track what shows up,
					and practise staying — without an account, and without anyone else reading.
				</p>
				<p class="status">In your pocket.</p>
				<div class="actions">
					<a class="primary" href={patterns.url}>Open Patterns</a>
					<a href={patterns.ios}>App Store</a>
					<a href={patterns.play}>Google Play</a>
				</div>
			</div>
		</article>

		<article class="room room-glowe">
			<div class="sky" aria-hidden="true">
				<img class="mark" src="/work/glowe.png" alt="" width="630" height="719" />
			</div>
			<div class="body">
				<p class="kicker">The morning that needs a light</p>
				<h3>Glowe</h3>
				<p>
					One small, warm practice a day. Not an endless feed of cards — a single ritual of
					reflecting, affirming, and letting a little light gather.
				</p>
				<p class="status">In your pocket.</p>
				<div class="actions">
					<a class="primary" href={glowe.url}>Open Glowe</a>
					<a href={glowe.ios}>App Store</a>
				</div>
			</div>
		</article>

		<article class="room room-kindling">
			<div class="sky" aria-hidden="true">
				<img class="mark mark-kindling" src="/work/kindling.png" alt="" width="512" height="512" />
			</div>
			<div class="body">
				<p class="kicker">The task that will not start</p>
				<h3>Kindling</h3>
				<p>
					For the frozen minute between knowing what to do and being able to begin. Not a planner.
					Not a streak. Just enough spark to take the first step.
				</p>
				<p class="status">Still taking shape.</p>
			</div>
		</article>
	</div>
</section>

<style>
	.intro {
		margin-bottom: clamp(2rem, 5vw, 3rem);
	}

	.rooms {
		display: grid;
		gap: 1.1rem;
	}

	.rooms > * {
		min-width: 0;
	}

	.room {
		display: flex;
		flex-direction: column;
		min-height: 100%;
		overflow: hidden;
		border: 1px solid rgb(50 56 67 / 10%);
		border-radius: 1.35rem;
		background: #fbfcfb;
		box-shadow: var(--shadow);
	}

	.sky {
		position: relative;
		display: grid;
		place-items: center;
		min-height: 9.5rem;
		padding: 1.4rem 1rem 0.4rem;
	}

	.mark {
		width: auto;
		height: 5.6rem;
		object-fit: contain;
	}

	.mark-tile {
		height: 5.2rem;
		width: 5.2rem;
		border-radius: 1.25rem;
		box-shadow: 0 10px 24px rgb(20 16 8 / 16%);
	}

	.mark-kindling {
		width: 6.2rem;
		height: 6.2rem;
		border-radius: 1.25rem;
		box-shadow: 0 10px 24px rgb(71 35 18 / 16%);
	}

	.room-patterns .sky {
		background:
			radial-gradient(circle at 50% 40%, rgb(255 215 0 / 26%), transparent 55%),
			linear-gradient(180deg, #f4eed4, #fbfcfb);
	}

	.room-glowe .sky {
		background:
			radial-gradient(circle at 50% 45%, rgb(196 176 232 / 36%), transparent 50%),
			linear-gradient(180deg, #ece7f4, #fbfcfb);
	}

	.room-kindling .sky {
		background:
			radial-gradient(circle at 50% 40%, rgb(232 112 58 / 24%), transparent 50%),
			linear-gradient(180deg, #f3ebe3, #fbfcfb);
	}

	.body {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
		padding: 0 1.35rem 1.45rem;
		flex: 1;
	}

	.kicker {
		color: var(--fog);
		font-family: var(--font-mono);
		font-size: 0.7rem;
		letter-spacing: 0.12em;
		text-transform: uppercase;
	}

	h3 {
		font-size: 1.85rem;
	}

	.body > p:not(.kicker):not(.status) {
		color: var(--fog);
	}

	.status {
		margin-top: auto;
		padding-top: 0.4rem;
		color: var(--pulse);
		font-family: var(--font-display);
		font-style: italic;
	}

	.actions {
		display: flex;
		flex-wrap: wrap;
		gap: 0.55rem 0.9rem;
		align-items: center;
		justify-content: space-between;
	}

	.actions a {
		color: var(--fog);
		font-size: 0.92rem;
		text-decoration-line: underline;
		text-decoration-color: rgb(77 110 78 / 45%);
		text-decoration-thickness: 1px;
		text-underline-offset: 0.22rem;
	}

	.actions a:hover {
		color: var(--moon);
	}

	.primary {
		color: #f4f6f3 !important;
		background: var(--leaf-ink);
		padding: 0.45rem 0.8rem;
		border-radius: 999px;
		font-weight: 700;
		text-decoration: none !important;
	}

	.primary:hover {
		background: var(--loop-dim);
	}

	.room-patterns {
		border-color: rgb(200 170 20 / 28%);
	}

	@media (min-width: 900px) {
		.rooms {
			grid-template-columns: repeat(3, minmax(0, 1fr));
			align-items: stretch;
		}
	}
</style>
