<script lang="ts">
    import { onMount } from "svelte";
    import { spring } from "svelte/motion";
    import { fly } from "svelte/transition";
    import { backOut } from "svelte/easing";
    import { gsap } from "gsap";
    import { goto } from "$app/navigation";

    // State management
    const reasons = [
        {
            text: "You have this incredible way of turning my quiet, introvert world into a beautiful melody. I never knew how much I needed your energy until I met you. ✨",
            emoji: "💖",
            gif: "./gif1.gif",
        },
        {
            text: "In your eyes, I found a safe place to belong. You aren't just someone I met; you're the person I was always waiting for, JC. 🌸",
            emoji: "💗",
            gif: "./gif2.gif",
        },
        {
            text: "I’ve seen your strength during the hardest times, and it inspires me every day. Your kindness is a light that makes everything around you brighter. 🕊️",
            emoji: "💕",
            gif: "./gif1.gif",
        },
        {
            text: "I’m so lucky to be the one who gets to listen to your dreams and hold your hand through it all. You are truly my most favorite person. 🌟",
            emoji: "🌸",
            gif: "./gif2.gif",
        },
    ];

    let currentReasonIndex = 0;
    /**
     * @type {any[]}
     */
    let displayedReasons: any[] = [];
    let isTransitioning = false;
    let isStoryMode = false;

    // Smooth spring cursor setup
    let cursorCoords = spring(
        { x: 0, y: 0 },
        { stiffness: 0.1, damping: 0.25 },
    );

    function handleMouseMove(e: MouseEvent) {
        cursorCoords.set({ x: e.clientX, y: e.clientY });
    }

    function displayNewReason() {
        if (isTransitioning || isStoryMode) return;
        isTransitioning = true;

        if (currentReasonIndex < reasons.length) {
            // Add next reason to the array
            displayedReasons = [
                ...displayedReasons,
                reasons[currentReasonIndex],
            ];
            currentReasonIndex++;

            // Create floating particle
            createFloatingElement();

            // Check if we hit the end
            if (currentReasonIndex === reasons.length) {
                isStoryMode = true;
            }

            setTimeout(() => {
                isTransitioning = false;
            }, 500);
        }
    }

    function handleButtonClick() {
        if (isStoryMode) {
            // Storylane Transition
            gsap.to("body", {
                opacity: 0,
                duration: 1,
                onComplete: () => {
                    goto("/memories");
                },
            });
        } else {
            // Normal click animation
            gsap.to(".shuffle-button", {
                scale: 0.9,
                duration: 0.1,
                yoyo: true,
                repeat: 1,
            });
            displayNewReason();
        }
    }

    // Floating particles (Keeping this as raw DOM for performance of random ephemeral elements)
    function createFloatingElement() {
        const elements = ["🌸", "✨", "💖", "🦋", "⭐"];
        const element = document.createElement("div");
        element.className = "floating";
        element.textContent =
            elements[Math.floor(Math.random() * elements.length)];
        element.style.left = Math.random() * window.innerWidth + "px";
        element.style.top = window.innerHeight + "px";
        element.style.fontSize = Math.random() * 20 + 15 + "px";

        document.body.appendChild(element);

        gsap.to(element, {
            y: -window.innerHeight - 100,
            x: `+=${Math.random() * 100 - 50}`, // Slight drift
            duration: Math.random() * 5 + 5,
            opacity: 0,
            ease: "power1.out",
            onComplete: () => element.remove(),
        });
    }

    onMount(() => {
        const interval = setInterval(createFloatingElement, 2000);
        return () => clearInterval(interval);
    });
</script>

<svelte:window on:mousemove={handleMouseMove} />

<div
    class="custom-cursor"
    style="transform: translate({$cursorCoords.x - 15}px, {$cursorCoords.y -
        15}px)"
>
    <svg viewBox="0 0 24 24">
        <path
            fill="#ff69b4"
            d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"
        />
    </svg>
</div>

<main class="container">
    <h1>Happy Birthday, JC! 💖</h1>

    <div class="reasons-container">
        {#each displayedReasons as reason (reason.text)}
            <div
                class="reason-card"
                in:fly={{ y: 50, duration: 600, easing: backOut }}
            >
                <div class="reason-text">{reason.emoji} {reason.text}</div>
                <div class="gif-overlay">
                    <img src={reason.gif} alt="Friendship Memory" />
                </div>
            </div>
        {/each}
    </div>

    <button
        class="shuffle-button {isStoryMode ? 'story-mode' : ''}"
        on:click={handleButtonClick}
    >
        {isStoryMode ? "Enter Our Storylane 💫" : "Click Here... 💕"}
    </button>

    <div class="reason-counter">
        {#if currentReasonIndex > 0 && !isStoryMode}
            Reason {currentReasonIndex} of {reasons.length}
        {:else if isStoryMode}
            Let's go! ✨
        {/if}
    </div>
</main>

<style>
    @import url("https://fonts.googleapis.com/css2?family=Bubblegum+Sans&family=Comic+Neue:wght@700&family=Quicksand:wght@500;700&display=swap");

    :global(body) {
        min-height: 100vh;
        margin: 0;
        background: linear-gradient(-45deg, #ffe6e6, #e6e6ff, #ffebf5, #fff0f5);
        background-size: 400% 400%;
        animation: gradientBG 15s ease infinite;
        font-family: "Quicksand", sans-serif;
        overflow-x: hidden;
        cursor: none; /* Hide default cursor */
    }

    .custom-cursor {
        width: 30px;
        height: 30px;
        position: fixed;
        top: 0;
        left: 0;
        pointer-events: none;
        z-index: 9999;
        mix-blend-mode: multiply; /* Looks better on light backgrounds */
    }

    .custom-cursor svg {
        width: 100%;
        height: 100%;
        filter: drop-shadow(0 2px 8px rgba(255, 105, 180, 0.6));
    }

    .container {
        max-width: 800px;
        margin: 0 auto;
        padding: 4rem 2rem;
        text-align: center;
        position: relative;
        z-index: 1;
    }

    h1 {
        font-family: "Bubblegum Sans", cursive;
        font-size: 3.5rem;
        color: #ff47a3;
        text-shadow: 3px 3px 6px rgba(255, 105, 180, 0.2);
        margin-bottom: 2rem;
        animation: floatTitle 3s ease-in-out infinite;
    }

    .reasons-container {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 1.5rem;
        margin-bottom: 2rem;
    }

    .reason-card {
        background: rgba(255, 255, 255, 0.7);
        backdrop-filter: blur(10px); /* Glassmorphism effect */
        border: 2px solid rgba(255, 255, 255, 0.8);
        border-radius: 24px;
        padding: 2rem;
        width: 100%;
        max-width: 600px;
        box-shadow: 0 10px 30px rgba(255, 105, 180, 0.1);
        transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        cursor: none;
        position: relative;
        overflow: hidden;
    }

    .reason-card:hover {
        transform: translateY(-8px) scale(1.02);
        box-shadow: 0 15px 35px rgba(255, 105, 180, 0.25);
    }

    .reason-text {
        font-size: 1.3rem;
        font-weight: 700;
        color: #4a4a4a;
        line-height: 1.5;
        position: relative;
        z-index: 2;
    }

    .gif-overlay {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(255, 255, 255, 0.95);
        display: flex;
        align-items: center;
        justify-content: center;
        opacity: 0;
        transition: opacity 0.3s ease;
        z-index: 1;
    }

    .gif-overlay img {
        max-height: 80%;
        border-radius: 12px;
    }

    .reason-card:hover .gif-overlay {
        opacity: 1;
    }

    .shuffle-button {
        background: linear-gradient(135deg, #ff69b4, #ff8da1);
        border: none;
        border-radius: 50px;
        padding: 1.2rem 2.5rem;
        font-size: 1.4rem;
        color: white;
        cursor: none;
        transition: all 0.3s;
        font-family: "Comic Neue", cursive;
        box-shadow: 0 8px 20px rgba(255, 105, 180, 0.4);
        font-weight: bold;
    }

    .shuffle-button:hover {
        box-shadow: 0 12px 25px rgba(255, 105, 180, 0.6);
        filter: brightness(1.1);
    }

    .shuffle-button.story-mode {
        background: linear-gradient(135deg, #9b6dff, #ff6dc7);
        box-shadow: 0 8px 20px rgba(155, 109, 255, 0.4);
        animation: pulseButton 2s infinite;
    }

    .reason-counter {
        font-size: 1.1rem;
        color: #ff69b4;
        margin-top: 1.5rem;
        font-weight: 700;
        opacity: 0.8;
    }

    /* Global animations */
    :global(.floating) {
        position: fixed;
        pointer-events: none;
        z-index: 0;
    }

    @keyframes gradientBG {
        0% {
            background-position: 0% 50%;
        }
        50% {
            background-position: 100% 50%;
        }
        100% {
            background-position: 0% 50%;
        }
    }

    @keyframes floatTitle {
        0%,
        100% {
            transform: translateY(0) rotate(0deg);
        }
        50% {
            transform: translateY(-10px) rotate(2deg);
        }
    }

    @keyframes pulseButton {
        0% {
            transform: scale(1);
        }
        50% {
            transform: scale(1.05);
        }
        100% {
            transform: scale(1);
        }
    }

    @media (max-width: 768px) {
        h1 {
            font-size: 2.5rem;
        }
        .reason-card {
            padding: 1.5rem;
        }
        .reason-text {
            font-size: 1.1rem;
        }
        .shuffle-button {
            font-size: 1.2rem;
            padding: 1rem 2rem;
        }
    }
</style>
