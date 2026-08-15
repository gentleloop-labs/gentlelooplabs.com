<script lang="ts">
	import '../app.css';
	import Footer from '$lib/components/Footer.svelte';
	import Nav from '$lib/components/Nav.svelte';
	import { page } from '$app/state';

	let { children } = $props();

	const home = $derived(page.url.pathname === '/');
</script>

<a class="skip-link" href="#main">Skip to content</a>
<Nav {home} />
<main id="main">
	{@render children()}
</main>
<Footer />
