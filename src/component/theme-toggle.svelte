<script>
    import { onMount, onDestroy } from 'svelte';

    const TRANSITION_MS = 300;

    let theme = 'dark';
    let timer;

    onMount(() => {
        theme = document.documentElement.dataset.theme === 'light' ? 'light' : 'dark';
    });

    onDestroy(() => clearTimeout(timer));

    const toggle = () => {
        const root = document.documentElement;

        theme = theme === 'dark' ? 'light' : 'dark';

        // Only animate while the theme is actually changing.
        root.classList.add('theme-transition');
        root.dataset.theme = theme;
        clearTimeout(timer);
        timer = setTimeout(() => root.classList.remove('theme-transition'), TRANSITION_MS + 20);

        try {
            localStorage.setItem('theme', theme);
        } catch (e) {
            // Private mode or blocked storage: the theme still applies for this session.
        }
    };
</script>

<button
    type="button"
    class="toggle"
    aria-label={theme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'}
    on:click={toggle}
>
    {#if theme === 'dark'}
        <span class="sun"></span>
    {:else}
        <span class="moon"><span class="moon-bite"></span></span>
    {/if}
</button>

<style>
    .toggle {
        position: absolute;
        top: 18px;
        right: 18px;
        display: flex;
        align-items: center;
        justify-content: center;
        width: 40px;
        height: 40px;
        padding: 0;
        border: none;
        border-radius: 12px;
        background: var(--toggle-bg);
        box-shadow: 0 2px 0 var(--toggle-shadow);
        cursor: pointer;
    }
    .toggle:hover {
        background: var(--toggle-hover);
    }
    .toggle:active {
        transform: translateY(2px);
        box-shadow: none;
    }
    /* Each swap replaces the icon element, so the animation replays. */
    @keyframes icon-in {
        from {
            opacity: 0;
            transform: rotate(-90deg) scale(0.6);
        }
        to {
            opacity: 1;
            transform: none;
        }
    }
    .sun,
    .moon {
        animation: icon-in 300ms ease;
    }
    .sun {
        width: 14px;
        height: 14px;
        border-radius: 999px;
        background: #ffc53d;
        box-shadow: 0 0 0 3px rgba(255, 197, 61, 0.3);
    }
    .moon {
        position: relative;
        width: 16px;
        height: 16px;
        border-radius: 999px;
        background: #f5efe4;
        box-shadow: inset 0 0 0 2px #2f2a3d;
        overflow: hidden;
    }
    .moon-bite {
        position: absolute;
        left: -5px;
        top: -5px;
        width: 13px;
        height: 13px;
        border-radius: 999px;
        background: #2f2a3d;
    }
    @media (prefers-reduced-motion: reduce) {
        .sun,
        .moon {
            animation: none;
        }
    }
</style>
