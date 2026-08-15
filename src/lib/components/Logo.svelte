<script lang="ts">
	/**
	 * Official mark lives at /logo.svg.
	 * Drop the real file over static/logo.svg when it arrives.
	 */
	let { size = 36 }: { size?: number } = $props();
</script>

<img
	class="mark"
	src="/logo.svg"
	alt=""
	width={size}
	height={size}
	style:width="{size}px"
	style:height="{size}px"
/>

<style>
	.mark {
		flex-shrink: 0;
		object-fit: contain;
	}
</style>
