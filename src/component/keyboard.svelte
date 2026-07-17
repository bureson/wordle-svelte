<script>
    export let keyStates = {};
    export let onKey;

    const rows = [
        ['q', 'w', 'e', 'r', 't', 'y', 'u', 'i', 'o', 'p'],
        ['a', 's', 'd', 'f', 'g', 'h', 'j', 'k', 'l'],
        ['Enter', 'z', 'x', 'c', 'v', 'b', 'n', 'm', 'Backspace']
    ];

    const labels = { Enter: 'ENTER', Backspace: '⌫' };

    // Buttons keep focus after a click, which would make a physical Enter press
    // re-fire the last key on top of the window handler.
    const press = (event, key) => {
        event.currentTarget.blur();
        onKey(key);
    };
</script>

<div class="keyboard">
    {#each rows as row}
        <div class="key-row">
            {#each row as key}
                <button
                    type="button"
                    class="key {keyStates[key] || ''}"
                    class:wide={key === 'Enter' || key === 'Backspace'}
                    class:enter={key === 'Enter'}
                    aria-label={key === 'Backspace' ? 'Backspace' : key}
                    on:click={(e) => press(e, key)}
                >
                    {labels[key] || key.toUpperCase()}
                </button>
            {/each}
        </div>
    {/each}
</div>

<style>
    .keyboard {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 6px;
    }
    .key-row {
        display: flex;
        gap: var(--key-gap);
    }
    .key {
        display: flex;
        align-items: center;
        justify-content: center;
        box-sizing: border-box;
        min-width: var(--key-width);
        height: var(--key-height);
        padding: 0 4px;
        border: none;
        border-radius: 10px;
        background: var(--key-bg);
        color: var(--key-text);
        box-shadow: 0 2px 0 var(--key-shadow);
        font-family: var(--font);
        font-size: 14px;
        font-weight: 800;
        cursor: pointer;
    }
    .key:hover {
        background: var(--key-hover);
    }
    .key:active {
        transform: translateY(2px);
        box-shadow: none;
    }
    .key.wide {
        min-width: var(--key-wide-width);
        padding: 0 8px;
        font-size: 16px;
    }
    .key.enter {
        background: var(--btn-bg);
        color: var(--btn-text);
        box-shadow: 0 2px 0 var(--btn-shadow);
        font-size: 11px;
        letter-spacing: 0.5px;
    }
    .key.enter:hover {
        background: var(--btn-hover);
    }
    .key.correct {
        background: var(--tile-correct-bg);
        color: var(--tile-correct-text);
        box-shadow: 0 2px 0 var(--tile-correct-shadow);
    }
    .key.misplaced {
        background: var(--tile-misplaced-bg);
        color: var(--tile-misplaced-text);
        box-shadow: 0 2px 0 var(--tile-misplaced-shadow);
    }
    .key.wrong {
        background: var(--key-wrong-bg);
        color: var(--key-wrong-text);
        box-shadow: none;
    }
    .key.correct:hover,
    .key.misplaced:hover,
    .key.wrong:hover {
        filter: brightness(1.08);
    }
</style>
