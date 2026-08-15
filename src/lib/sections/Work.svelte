<script lang="ts">
	import { patterns } from '$lib/data/site';
</script>

<section class="section" id="work" aria-labelledby="work-title">
	<div class="wrap intro">
		<p class="eyebrow">What we are making</p>
		<h2 id="work-title" class="section-title">Three rooms in the same house.</h2>
		<p class="lede">
			Each app is a different hour of the same care. One is already in your pocket. The others are
			still arriving.
		</p>
	</div>

	<div class="wrap rooms">
		<article class="room room-patterns">
			<div class="sky" aria-hidden="true">
				<svg viewBox="0 0 280 110" fill="none">
					<path
						d="M78 58
							C 78 28, 118 16, 154 28
							C 196 42, 222 38, 214 62
							C 206 88, 154 96, 118 86
							C 88 78, 78 72, 78 58"
						stroke="currentColor"
						stroke-width="1.5"
						stroke-linecap="round"
					/>
				</svg>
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
				<span class="orb"></span>
			</div>
			<div class="body">
				<p class="kicker">The morning that needs a light</p>
				<h3>Glowe</h3>
				<p>
					One small, warm practice a day. Not an endless feed of cards — a single ritual of
					reflecting, affirming, and letting a little light gather.
				</p>
				<p class="status">Finding its way to you.</p>
			</div>
		</article>

		<article class="room room-kindling">
			<div class="sky" aria-hidden="true">
				<span class="ember"></span>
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
		border: 1px solid rgb(232 238 233 / 8%);
		border-radius: 1.35rem;
		background: var(--pool);
		box-shadow: var(--shadow);
	}

	.sky {
		position: relative;
		display: grid;
		place-items: center;
		min-height: 7.5rem;
		color: rgb(127 186 166 / 70%);
	}

	.sky svg {
		width: 80%;
		opacity: 0.85;
	}

	.room-patterns .sky {
		background:
			radial-gradient(circle at 20% 80%, rgb(127 186 166 / 10%), transparent 50%),
			linear-gradient(180deg, #1a2b30, var(--pool));
	}

	.room-glowe .sky {
		background:
			radial-gradient(circle at 50% 55%, rgb(196 176 232 / 28%), transparent 42%),
			linear-gradient(180deg, #241e32, var(--pool));
	}

	.room-kindling .sky {
		background:
			radial-gradient(circle at 50% 60%, rgb(232 140 80 / 22%), transparent 40%),
			linear-gradient(180deg, #2a1d18, var(--pool));
	}

	.orb,
	.ember {
		width: 3.4rem;
		height: 3.4rem;
		border-radius: 50%;
	}

	.orb {
		background: radial-gradient(circle at 35% 30%, #f7f1ff, #b9a6e4 42%, #6d5aa8 78%);
		box-shadow: 0 0 36px rgb(180 160 230 / 35%);
	}

	.ember {
		width: 1.15rem;
		height: 1.15rem;
		background: radial-gradient(circle at 35% 30%, #ffe7b0, #e07a3a 60%, #8a3518);
		box-shadow:
			0 0 22px rgb(224 122 58 / 55%),
			0 0 2px #ffd89a;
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
	}

	.actions a {
		color: var(--fog);
		font-size: 0.92rem;
		text-decoration: none;
	}

	.actions a:hover {
		color: var(--moon);
	}

	.primary {
		color: var(--night) !important;
		background: var(--loop);
		padding: 0.45rem 0.8rem;
		border-radius: 999px;
		font-weight: 700;
	}

	.primary:hover {
		background: #93cbb8;
	}

	.room-patterns {
		border-color: rgb(127 186 166 / 22%);
	}

	@media (min-width: 900px) {
		.rooms {
			grid-template-columns: repeat(3, minmax(0, 1fr));
			align-items: stretch;
		}
	}
</style>
