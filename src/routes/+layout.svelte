<script lang="ts">
	import '../app.css';
	import { browser } from '$app/environment';
	// import { type Snippet } from 'svelte';
    // let { children }: { children: Snippet } = $props();
	import favicon from '$lib/assets/favicon.svg';
  	import { page } from '$app/state';
	// import Footer from '$lib/Components/Footer.svelte';
	// import Header from '$lib/Components/Header.svelte';
	// import { page } from '$app/state';
	// import TopHeader from '$lib/Components/TopHeader.svelte';

	let { children } = $props();

	export const SSR = false;
	export const CSR = true;

	if(browser) {
		document.documentElement.style.scrollBehavior = 'smooth';
	};
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>


<main id="single-page-content"class="m-auto min-h-screen bg-gradient-to-br from-red-50 to-amber-50">
	<!-- <Header />
	<TopHeader /> -->
	{#if page.status === 200 && CSR }  // This is for specify a page rendering type
		{@render children()}
	{/if}
	<!-- <Footer /> -->
</main>




