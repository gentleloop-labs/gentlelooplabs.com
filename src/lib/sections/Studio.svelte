<section class="section studio" id="studio" aria-labelledby="studio-title">
	<div class="wrap">
		<p class="eyebrow">How we build</p>
		<h2 id="studio-title" class="section-title">Care, then code.</h2>
		<ul class="principles">
			<li>
				<h3>Private by default</h3>
				<p>
					What you write stays with you. We do not need your account, your cloud, or your feed to be
					useful.
				</p>
			</li>
			<li>
				<h3>Small on purpose</h3>
				<p>One job, done gently. No streaks designed to scold you. Coming back is enough.</p>
			</li>
			<li>
				<h3>Not a replacement for care</h3>
				<p>
					These are companions, not clinics. If you need a person, please go to a person. The apps
					will still be here when you return.
				</p>
			</li>
		</ul>
	</div>
</section>

<style>
	.principles {
		display: grid;
		gap: 1.4rem 2rem;
		margin: 2.4rem 0 0;
		padding: 0;
		list-style: none;
	}

	li {
		padding-top: 1rem;
		border-top: 1px solid var(--reed);
	}

	h3 {
		margin-bottom: 0.45rem;
		font-size: 1.55rem;
	}

	p {
		color: var(--fog);
		max-width: 34rem;
	}

	@media (min-width: 800px) {
		.principles {
			grid-template-columns: repeat(3, minmax(0, 1fr));
		}
	}
</style>
