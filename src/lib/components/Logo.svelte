<script lang="ts">
	let { size = 40 }: { size?: number } = $props();
</script>

<img
	class="mark"
	src="/logo.png"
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
