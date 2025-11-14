<script lang='ts'>
    import { onMount, onDestroy } from "svelte";
    import { Github, Linkedin } from '@lucide/svelte';

    let current = $state("home");
    let passedAnchor = $state(false);

    onMount(() => {
        const target = document.querySelector("#home");
        if (!target) return;

        const observer = new IntersectionObserver((entries) => {
            for (const entry of entries)
                passedAnchor = !entry.isIntersecting
        }, { threshold: 0.1 });

        observer.observe(target);

        onDestroy(() => {
            observer.disconnect();
        })
    })

    const handleNavClick = (currentElement: string) => {
        current = currentElement
	}
</script>

<div class={['fixed w-full text-dark flex justify-between items-center px-10 py-2 z-100 duration-300 transition-colors', passedAnchor && 'bg-light/80 backdrop-blur-sm shadow-md']}>
    <!-- <enhanced:img src="$lib/Img/logo.png" alt="Eliott Avetand" class="select-none pointer-events-none w-10" /> -->
    <nav class="">
        <a href="/" class='link uppercase' class:active={current === 'home'} onclick={() => handleNavClick('home')}>Home</a>
        <a href="/projects" class='link uppercase' class:active={current === 'projects'} onclick={() => handleNavClick('projects')}>Projects</a>
        <a href="/experience" class='link uppercase' class:active={current === 'experience'} onclick={() => handleNavClick('experience')}>Experience</a>
        <a href="/education" class='link uppercase' class:active={current === 'education'} onclick={() => handleNavClick('education')}>Education</a>
    </nav>
    <div class="flex items-center self-end justify-end">
        <a href="https://github.com/Eliott-Avetand" class="mx-2"><Github /></a>
        <a href="https://www.linkedin.com/in/eliott-avetand/" class="mx-2"><Linkedin /></a>
        <a href="mailto:soryoz03@gmail.com" class='bg-accent px-2 ml-5 py-1 rounded-sm cursor-pointer'>Contact</a>
    </div>
</div>

<style>
    @reference "../../../app.css";

    .link {
        position: relative;
        @apply mx-5 pb-1;
    }

    .link:hover::after {
        left: 0;
        width: 100%;
    }

    .link::after {
        transition: all .3s;
        content: '';
        width: 0;
        height: 1px;
        position: absolute;
        right: 0;
        bottom: 0;
        @apply bg-accent;
    }

    .active {
        text-shadow: 0px 0px 10px;
        @apply text-shadow-dark;
    }

    .active::after {
        left: 0;
        width: 100%;
    }
</style>