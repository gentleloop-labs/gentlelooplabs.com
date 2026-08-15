<script lang="ts">
	import { onMount } from 'svelte';

	let path: SVGPathElement | undefined = $state();
	let length = $state(1800);
	let ready = $state(false);

	onMount(() => {
		if (path) {
			length = path.getTotalLength();
		}
		requestAnimationFrame(() => {
			ready = true;
		});
	});
</script>

<div class="loop" class:ready aria-hidden="true">
	<svg viewBox="0 0 1000 560" fill="none" xmlns="http://www.w3.org/2000/svg">
		<defs>
			<linearGradient
				id="loop-stroke"
				x1="120"
				y1="80"
				x2="880"
				y2="480"
				gradientUnits="userSpaceOnUse"
			>
				<stop stop-color="#789c79" />
				<stop offset="0.55" stop-color="#5e845f" />
				<stop offset="1" stop-color="#323843" />
			</linearGradient>
			<filter id="loop-glow" x="-8%" y="-8%" width="116%" height="116%">
				<feGaussianBlur stdDeviation="6" result="blur" />
				<feMerge>
					<feMergeNode in="blur" />
					<feMergeNode in="SourceGraphic" />
				</feMerge>
			</filter>
		</defs>
		<path
			class="echo"
			d="M 250 290
				C 250 170, 380 110, 520 130
				C 680 152, 790 230, 770 330
				C 750 430, 610 470, 460 450
				C 330 432, 250 390, 250 290"
		/>
		<path
			bind:this={path}
			class="stroke"
			d="M 188 286
				C 176 128, 368 58, 528 86
				C 722 116, 868 208, 846 328
				C 824 456, 638 508, 432 484
				C 256 462, 164 396, 188 286"
			stroke="url(#loop-stroke)"
			stroke-width="2.4"
			stroke-linecap="round"
			filter="url(#loop-glow)"
			style:stroke-dasharray={length}
			style:stroke-dashoffset={ready ? 0 : length}
		/>
	</svg>
</div>

<style>
	.loop {
		width: 100%;
		max-width: 100%;
		min-width: 0;
		pointer-events: none;
		user-select: none;
	}

	svg {
		width: 100%;
		height: auto;
		overflow: hidden;
		display: block;
	}

	.stroke {
		transition: stroke-dashoffset 3.4s var(--ease);
	}

	.echo {
		fill: none;
		stroke: rgb(120 156 121 / 35%);
		stroke-width: 1.2;
		opacity: 0;
	}

	.ready .echo {
		animation: settle 2.4s 1.6s var(--ease) forwards;
	}

	@keyframes settle {
		to {
			opacity: 1;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.stroke {
			transition: none;
			stroke-dashoffset: 0 !important;
		}

		.echo {
			opacity: 1;
			animation: none;
		}
	}
</style>
