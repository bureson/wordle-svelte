<script>
    import { onDestroy } from 'svelte';
    import Letter from '../component/letter.svelte';
    import Keyboard from '../component/keyboard.svelte';
    import ThemeToggle from '../component/theme-toggle.svelte';

    // Reveal timings from mockups 7a (win) and 7b (lose).
    const REVEAL_STEP_MS = 200;
    const WIN_DELAY_MS = 650;
    const SHAKE_DELAY_MS = 450;
    const SHAKE_MS = 700;

    let rightWordList = ['adolf', 'adela', 'alena', 'alice', 'alois', 'aneta', 'bohus', 'cyril', 'elias', 'erika', 'evzen', 'fanda', 'filip', 'hanka', 'honza', 'hynek', 'irena', 'jakub', 'jarda', 'jirka', 'jitka', 'josef', 'kamil', 'karel', 'klara', 'kvido', 'lenka', 'libor', 'lubos', 'ludek', 'marek', 'marie', 'matej', 'milan', 'mirek', 'nikol', 'ondra', 'oskar', 'petra', 'pavel', 'pavla', 'radek', 'radim', 'robin', 'roman', 'sarka', 'silva', 'terka', 'tomas', 'verka', 'vilma', 'vojta', 'terez', 'zdena', 'zlata', 'zofie', 'zorka'];
    let rightWord = rightWordList[Math.floor(Math.random() * rightWordList.length)];
    let wordList = [''];

    let round = 0;
    let success = false;
    let failed = false;
    let indexList = Array.from(Array(5).keys());
    let roundList = Array.from(Array(6).keys());

    // Rows fully turned over. The row at `revealingRound` is mid-flip, with
    // `revealedTiles` of its letters shown so far.
    let revealedRows = 0;
    let revealingRound = -1;
    let revealedTiles = 0;
    let shaking = false;

    let interval;
    let timer;

    $: busy = revealingRound !== -1 || shaking;
    $: gameOver = success || failed;

    onDestroy(() => {
        clearInterval(interval);
        clearTimeout(timer);
    });

    const handleKey = (key) => {
        if (gameOver || busy) return;

        const word = wordList[round] || '';

        if (key === 'Backspace') {
            wordList[round] = word.slice(0, -1);
            return;
        }

        if (key === 'Enter') {
            if (word.length === 5) revealRow();
            return;
        }

        if (word.length < 5) {
            wordList[round] = word + key;
        }
    };

    // Turn the submitted row over one tile at a time, then settle into the next
    // round, the win overlay, or the lose shake.
    const revealRow = () => {
        const isWin = wordList[round] === rightWord;
        const isLastRound = round + 1 >= 6;

        revealingRound = round;
        revealedTiles = 0;

        interval = setInterval(() => {
            revealedTiles++;
            if (revealedTiles < 5) return;

            clearInterval(interval);
            revealedRows = round + 1;
            revealingRound = -1;

            if (isWin) {
                timer = setTimeout(() => (success = true), WIN_DELAY_MS);
            } else if (isLastRound) {
                timer = setTimeout(() => {
                    shaking = true;
                    timer = setTimeout(() => {
                        shaking = false;
                        failed = true;
                    }, SHAKE_MS);
                }, SHAKE_DELAY_MS);
            } else {
                round++;
                wordList[round] = '';
            }
        }, REVEAL_STEP_MS);
    };

    const onKeyDown = (e) => {
        if (e.metaKey || e.ctrlKey || e.altKey) return;

        const key = e.key.length === 1 ? e.key.toLowerCase() : e.key;
        if (key === 'Enter' || key === 'Backspace' || /^[a-z]$/.test(key)) {
            e.preventDefault();
            handleKey(key);
        }
    };

    const resetGame = () => {
        clearInterval(interval);
        clearTimeout(timer);
        round = 0;
        success = false;
        failed = false;
        wordList = [''];
        revealedRows = 0;
        revealingRound = -1;
        revealedTiles = 0;
        shaking = false;
        rightWord = rightWordList[Math.floor(Math.random() * rightWordList.length)];
    };

    const letterGetter = (wordList, roundIndex, letterIndex) => {
        const word = wordList[roundIndex] || '';
        const letter = word[letterIndex] || '';
        return letter;
    };

    const evaluateWord = (guess, rightWord) => {
        const result = Array(guess.length).fill('wrong');
        const rightLetters = rightWord.split('');

        for (let i = 0; i < guess.length; i++) {
            if (guess[i] === rightLetters[i]) {
                result[i] = 'correct';
                rightLetters[i] = null; // Note: consume letter
            }
        }

        for (let i = 0; i < guess.length; i++) {
            if (result[i] === 'correct') continue;

            const index = rightLetters.indexOf(guess[i]);
            if (index !== -1) {
                result[i] = 'misplaced';
                rightLetters[index] = null; // Note: consume existence
            }
        }

        return result;
    };

    const classGetter = (wordList, roundIndex, letterIndex, revealedRows, revealingRound, revealedTiles) => {
        const shown =
            roundIndex < revealedRows ||
            (roundIndex === revealingRound && letterIndex < revealedTiles);
        if (!shown) return 'early';

        return evaluateWord(wordList[roundIndex], rightWord)[letterIndex];
    };

    const RANK = { wrong: 0, misplaced: 1, correct: 2 };

    $: keyStates = wordList.slice(0, revealedRows).reduce((states, guess) => {
        evaluateWord(guess, rightWord).forEach((state, i) => {
            const letter = guess[i];
            if (!(letter in states) || RANK[state] > RANK[states[letter]]) {
                states[letter] = state;
            }
        });
        return states;
    }, {});

    $: dotStates = roundList.map((i) => {
        if (i < revealedRows) return 'used';
        if (i === round) return 'current';
        return 'idle';
    });
</script>

<div class="page">
    <div class="card">
        <ThemeToggle />

        <div class="header">
            <h1>Wordle <span>in Svelte</span></h1>
            <p class="tagline">Guess the Czech name — five letters, six tries!</p>
            <div class="dots">
                {#each dotStates as state}
                    <span class="dot {state}"></span>
                {/each}
            </div>
        </div>

        <div class="game">
            {#each roundList as roundIndex}
                <div class="round-row" class:shaking={shaking && roundIndex === round}>
                    {#each indexList as letterIndex}
                        <Letter
                            className={classGetter(wordList, roundIndex, letterIndex, revealedRows, revealingRound, revealedTiles)}
                            letter={letterGetter(wordList, roundIndex, letterIndex)}
                        />
                    {/each}
                </div>
            {/each}
        </div>

        <Keyboard {keyStates} onKey={handleKey} />

        <p class="footer">Built with SvelteKit · <a href="https://kit.svelte.dev">kit.svelte.dev</a></p>

        <!-- Kept mounted so it can fade in over the finished board. -->
        <div class="overlay" class:shown={gameOver} aria-hidden={!gameOver}>
            {#if success}
                <div class="win-word">
                    {#each rightWord.split('') as letter}
                        <span class="win-tile">{letter.toUpperCase()}</span>
                    {/each}
                </div>
                <div class="result-text">
                    <p class="result-title">You got it!</p>
                    <p class="result-sub">{rightWord.toUpperCase()} in {round + 1} {round === 0 ? 'guess' : 'guesses'}</p>
                </div>
                <button class="btn" on:click={resetGame}>Play again</button>
            {:else if failed}
                <div class="result-text">
                    <p class="result-title">So close!</p>
                    <p class="result-sub">Out of guesses. The name was</p>
                    <div class="answer">
                        {#each rightWord.split('') as letter}
                            <span class="answer-tile">{letter.toUpperCase()}</span>
                        {/each}
                    </div>
                </div>
                <button class="btn neutral" on:click={resetGame}>Try again</button>
            {/if}
        </div>
    </div>
</div>

<svelte:window on:keydown={onKeyDown} />

<svelte:head>
	<title>Wordle</title>
</svelte:head>

<style>
    .page {
        display: flex;
        justify-content: center;
        box-sizing: border-box;
        min-height: 100vh;
        padding: 24px clamp(12px, 4vw, 24px);
    }
    .card {
        /* margin auto centres vertically without clipping when the game is
           taller than the viewport, which flex centring would do. */
        margin: auto;
        position: relative;
        box-sizing: border-box;
        width: fit-content;
        max-width: 100%;
        padding: 40px clamp(16px, 5vw, 36px) 32px;
        border-radius: 24px;
        background: var(--card-bg);
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 24px;
        user-select: none;
        overflow: hidden;
    }
    .header {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 8px;
        width: 100%;
        text-align: center;
    }
    h1 {
        margin: 0;
        /* Scales down and, failing that, wraps rather than sliding under the
           toggle pinned in the card corner. */
        max-width: calc(100% - 88px);
        font-size: clamp(24px, 7.5vw, 36px);
        font-weight: 900;
        line-height: 1.1;
        letter-spacing: -0.5px;
        color: var(--text);
    }
    h1 span {
        color: var(--accent);
    }
    .tagline {
        margin: 0;
        max-width: 100%;
        font-size: 14px;
        font-weight: 700;
        line-height: 1.5;
        color: var(--muted);
    }
    .dots {
        display: flex;
        gap: 5px;
        margin-top: 4px;
    }
    .dot {
        width: 10px;
        height: 10px;
        border-radius: 999px;
        background: var(--dot-idle);
    }
    .dot.used {
        background: var(--tile-correct-bg);
    }
    .dot.current {
        background: var(--tile-misplaced-bg);
    }
    .game {
        display: flex;
        flex-direction: column;
        gap: var(--tile-gap);
    }
    .round-row {
        display: flex;
        gap: var(--tile-gap);
    }
    .round-row.shaking {
        animation: shake 0.5s ease;
    }
    .overlay {
        position: absolute;
        inset: 0;
        border-radius: 24px;
        background: var(--overlay-bg);
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        gap: 18px;
        opacity: 0;
        transform: translateY(16px) scale(0.96);
        pointer-events: none;
        transition: opacity 0.4s ease, transform 0.45s cubic-bezier(0.34, 1.56, 0.64, 1);
    }
    .overlay.shown {
        opacity: 1;
        transform: none;
        pointer-events: auto;
    }
    .result-text {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 8px;
        text-align: center;
    }
    .result-title {
        margin: 0;
        font-size: 24px;
        font-weight: 900;
        color: var(--text);
    }
    .result-sub {
        margin: 0;
        font-size: 13px;
        font-weight: 700;
        color: var(--muted);
    }
    .win-word {
        display: flex;
        gap: 6px;
    }
    .win-tile {
        display: flex;
        align-items: center;
        justify-content: center;
        width: 42px;
        height: 42px;
        border-radius: 11px;
        font-size: 20px;
        font-weight: 900;
        background: var(--tile-correct-bg);
        color: var(--tile-correct-text);
        box-shadow: 0 3px 0 var(--tile-correct-shadow);
    }
    .win-tile:nth-child(1) { transform: rotate(-4deg); }
    .win-tile:nth-child(2) { transform: rotate(3deg); }
    .win-tile:nth-child(3) { transform: rotate(-2deg); }
    .win-tile:nth-child(4) { transform: rotate(4deg); }
    .win-tile:nth-child(5) { transform: rotate(-3deg); }
    .answer {
        display: flex;
        gap: 4px;
    }
    .answer-tile {
        display: flex;
        align-items: center;
        justify-content: center;
        width: 30px;
        height: 30px;
        border-radius: 8px;
        font-size: 15px;
        font-weight: 900;
        background: var(--btn-bg);
        color: var(--btn-text);
        box-shadow: 0 2px 0 var(--btn-shadow);
    }
    .btn {
        padding: 11px 26px;
        border: none;
        border-radius: 999px;
        background: var(--btn-bg);
        color: var(--btn-text);
        box-shadow: 0 3px 0 var(--btn-shadow);
        font-family: var(--font);
        font-size: 14px;
        font-weight: 800;
        cursor: pointer;
    }
    .btn:hover {
        background: var(--btn-hover);
    }
    .btn:active {
        transform: translateY(3px);
        box-shadow: none;
    }
    .btn.neutral {
        background: var(--btn-neutral-bg);
        color: var(--btn-neutral-text);
        box-shadow: 0 3px 0 var(--btn-neutral-shadow);
    }
    .btn.neutral:hover {
        background: var(--btn-neutral-hover);
    }
    .footer {
        margin: 0;
        font-size: 12px;
        font-weight: 700;
        color: var(--footer);
    }
    .footer a {
        color: var(--accent);
        text-decoration: none;
    }
    /* Keep the overlay's fade (no movement), drop the travel and the shake. */
    @media (prefers-reduced-motion: reduce) {
        .round-row.shaking {
            animation: none;
        }
        .overlay {
            transform: none;
            transition: opacity 0.4s ease;
        }
    }
</style>
