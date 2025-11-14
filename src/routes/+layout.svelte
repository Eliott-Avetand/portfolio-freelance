<script lang="ts">
	import '../app.css';
    import { onDestroy, onMount } from "svelte";
    import Navbar from '$lib/components/navigation/Navbar.svelte';

	let { children } = $props();
    let showLanding = $state(false)
    let startFadeOut = $state(false)

    onMount(() => {
        const alreadyVisited = localStorage.getItem('visited');

		if (!alreadyVisited) {
			showLanding = true;
			localStorage.setItem('visited', 'true');

            const fadeTimeout = setTimeout(async () => {
				startFadeOut = true;
			}, 3000);

			const hideTimeout = setTimeout(async () => {
				showLanding = false;
			}, 4000);

            onDestroy(() => {
                clearTimeout(fadeTimeout);
                clearTimeout(hideTimeout);
            });
		} else 
            startFadeOut = true
    })

</script>

<!-- {#if showLanding}
	<Landing transitionOut={startFadeOut} />
{/if} -->
    
{#if startFadeOut}
    <Navbar />
    <!-- <Burger /> -->

    {@render children()}

    <!-- <Footer /> -->
{/if}