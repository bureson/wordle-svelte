<script>
    export let className;
    export let letter;

    $: upperLetter = letter.toUpperCase();
</script>

<div class="letter {className}" class:filled={letter !== ''}>
    {upperLetter}
</div>

<style>
    .letter {
        display: flex;
        align-items: center;
        justify-content: center;
        box-sizing: border-box;
        width: var(--tile-size);
        height: var(--tile-size);
        border: 2px solid transparent;
        border-radius: 14px;
        font-size: var(--tile-font);
        font-weight: 900;
        line-height: 1;
        transition: background-color 0.2s, color 0.2s;
    }
    .letter.early {
        background: var(--tile-empty-bg);
        border-color: var(--tile-empty-border);
        color: var(--text);
        box-shadow: 0 2px 0 var(--tile-empty-shadow);
    }
    .letter.early.filled {
        border-color: var(--tile-filled-border);
    }
    /* Each tile pops as the row reveals; the class arrives one tile at a time,
       so the animation starts staggered without any per-tile delay. */
    .letter.correct,
    .letter.misplaced,
    .letter.wrong {
        animation: pop 0.35s ease;
    }
    .letter.correct {
        background: var(--tile-correct-bg);
        color: var(--tile-correct-text);
        box-shadow: 0 3px 0 var(--tile-correct-shadow);
    }
    .letter.misplaced {
        background: var(--tile-misplaced-bg);
        color: var(--tile-misplaced-text);
        box-shadow: 0 3px 0 var(--tile-misplaced-shadow);
    }
    .letter.wrong {
        background: var(--tile-wrong-bg);
        color: var(--tile-wrong-text);
        box-shadow: 0 3px 0 var(--tile-wrong-shadow);
    }
    @media (prefers-reduced-motion: reduce) {
        .letter.correct,
        .letter.misplaced,
        .letter.wrong {
            animation: none;
        }
    }
</style>
