<script lang="ts">
    import { onMount, onDestroy } from "svelte";
    import { fly, fade, scale } from "svelte/transition";
    import { backOut, cubicOut } from "svelte/easing";
    import { gsap } from "gsap";
    import { ScrollTrigger } from "gsap/ScrollTrigger";
    import { browser } from "$app/environment";
    import confetti from "canvas-confetti";
    import { goto } from "$app/navigation";

    gsap.registerPlugin(ScrollTrigger);
    let showSuccessMessage = false;

    function handleYes() {
        // 1. Confetti portlashi (Rangli yurakchalar va lentalar)
        const duration = 5 * 1000;
        const animationEnd = Date.now() + duration;
        const defaults = {
            startVelocity: 30,
            spread: 360,
            ticks: 60,
            zIndex: 0,
        };

        const randomInRange = (min: number, max: number) =>
            Math.random() * (max - min) + min;

        const interval: any = setInterval(function () {
            const timeLeft = animationEnd - Date.now();

            if (timeLeft <= 0) {
                return clearInterval(interval);
            }

            const particleCount = 50 * (timeLeft / duration);

            // Ikki tomondan confetti otish
            confetti({
                ...defaults,
                particleCount,
                origin: { x: randomInRange(0.1, 0.3), y: Math.random() - 0.2 },
            });
            confetti({
                ...defaults,
                particleCount,
                origin: { x: randomInRange(0.7, 0.9), y: Math.random() - 0.2 },
            });
        }, 250);

        // 2. Ekranda maxsus xabar chiqarish
        showSuccessMessage = true;

        // 3. Biroz kutib keyin Home'ga o'tish (ixtiyoriy)
        // setTimeout(() => navigateHome(), 7000);
    }

    // Placeholder for your actual image and GIF paths
    // Make sure these paths are correct relative to your public folder or assets
    const storyData = [
        {
            title: "The Birthday Glitch 🎂",
            text: "I met you on my birthday... honestly, worst gift ever? Just kidding! I know you hate me, but you instantly brought so much light (and chaos) into my life. Best birthday glitch ever! ✨",
            image: "./j2.jpg",
            animationDelay: 0.5,
        },
        {
            title: "Mistress or Soulmate? 📱",
            text: "Whenever I'm quiet, you're like 'u texting with ur mistress?'. Dude, you ARE the mistress, the best friend, and the biggest headache—all in one. Your laugh is infectious, even when you're being 'cringe'. 😂💖",
            image: "./j5.jpg",
            animationDelay: 1,
        },
        {
            title: "The Rock for my Skippy 🕊️",
            text: "This year started difficult for you, and losing Grandma was so hard. I know I'm the quiet silent, but staying by your side during the storms is my greatest honor. I'm always here for you, JC. 🛡️🌸",
            image: "./j4.jpg",
            animationDelay: 1.5,
        },
        {
            title: "Whatever Dude... I Love U Pro Max! 🥂",
            text: "I know you'll call this whole website 'cringe, cringe, cringe', but Hawky doesn't care. I'm ready for all the adventures, sarcasm, and 'whatever' moments we'll share. You're officially stuck with me now! 🦅🦘",
            image: "./gif2.gif",
            animationDelay: 2,
        },
    ];

    let cursor: HTMLElement | null = null;
    let requestId: number | null = null;
    let cursorX = 0;
    let cursorY = 0;
    let targetX = 0;
    let targetY = 0;

    function animateCursor() {
        if (!browser || !cursor) return;

        // lerp (linear interpolation) bilan yumshoq harakat
        cursorX += (targetX - cursorX) * 0.18; // 0.18 → tezlik (0.1-0.3 oralig'ida yaxshi)
        cursorY += (targetY - cursorY) * 0.18;

        // transform bilan pozitsiyani yangilash (eng silliq usul)
        cursor.style.transform = `translate(${cursorX}px, ${cursorY}px) translate(-50%, -50%)`;

        requestId = requestAnimationFrame(animateCursor);
    }

    function onMouseMove(e: MouseEvent) {
        targetX = e.clientX;
        targetY = e.clientY;
    }

    onMount(() => {
        if (!browser) return;

        cursor = document.querySelector(".custom-cursor") as HTMLElement;
        if (!cursor) return;

        window.addEventListener("mousemove", onMouseMove);

        requestId = requestAnimationFrame(animateCursor);
        gsap.set("body", { opacity: 1 });
        // GSAP ScrollTrigger for story sections
        storyData.forEach((_, index) => {
            gsap.from(`.story-card-${index}`, {
                opacity: 0,
                y: 100,
                scale: 0.9,
                duration: 1,
                ease: "power3.out",
                scrollTrigger: {
                    trigger: `.story-card-${index}`,
                    start: "top 80%", // When top of card enters 80% of viewport
                    end: "bottom 20%",
                    toggleActions: "play reverse play reverse",
                    // markers: true, // Uncomment for debugging scroll trigger
                },
            });
            gsap.from(`.story-card-${index} img`, {
                opacity: 0,
                x: index % 2 === 0 ? -50 : 50,
                scale: 0.8,
                duration: 1.2,
                ease: "power3.out",
                scrollTrigger: {
                    trigger: `.story-card-${index}`,
                    start: "top 75%",
                    toggleActions: "play reverse play reverse",
                },
            });
            gsap.from(`.story-card-${index} h2`, {
                opacity: 0,
                y: -20,
                duration: 0.8,
                delay: 0.2,
                ease: "power2.out",
                scrollTrigger: {
                    trigger: `.story-card-${index}`,
                    start: "top 70%",
                    toggleActions: "play reverse play reverse",
                },
            });
            gsap.from(`.story-card-${index} p`, {
                opacity: 0,
                y: -10,
                duration: 0.8,
                delay: 0.4,
                ease: "power2.out",
                scrollTrigger: {
                    trigger: `.story-card-${index}`,
                    start: "top 65%",
                    toggleActions: "play reverse play reverse",
                },
            });
        });

        // Final CTA animation
        gsap.from(".final-cta", {
            opacity: 0,
            y: 50,
            duration: 1.5,
            ease: "elastic.out(1, 0.5)",
            scrollTrigger: {
                trigger: ".final-cta",
                start: "top 90%",
                toggleActions: "play none none none",
            },
        });
    });

    onDestroy(() => {
        if (!browser) return;

        window.removeEventListener("mousemove", onMouseMove);

        if (requestId !== null) {
            cancelAnimationFrame(requestId);
        }

        // ScrollTrigger tozalash (agar kerak bo'lsa)
        ScrollTrigger.getAll().forEach((trigger) => trigger.kill());
    });

    function navigateHome() {
        gsap.to("body", {
            opacity: 0,
            duration: 1,
            onComplete: () => {
                goto("/"); // Adjust if your home route is different
            },
        });
    }
</script>

<svelte:head>
    <title>Our Storylane 💖</title>
</svelte:head>

<div class="custom-cursor">
    <svg viewBox="0 0 24 24">
        <path
            fill="#ff69b4"
            d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"
        />
    </svg>
</div>

<main class="storylane-container">
    <h1 in:fly={{ y: -50, duration: 800, easing: cubicOut, delay: 0.2 }}>
        Our Unforgettable Journey 💖
    </h1>

    {#each storyData as story, i}
        <section
            class="story-card story-card-{i} {i % 2 === 0
                ? 'left-aligned'
                : 'right-aligned'}"
        >
            <div class="story-content">
                <h2>{story.title}</h2>
                <p>{story.text}</p>
            </div>
            <div class="story-image-wrapper">
                <img src={story.image} alt={story.title} />
            </div>
        </section>
    {/each}

    <div class="final-cta">
        {#if !showSuccessMessage}
            <p class="emotional-text">
                JC, you've faced so much this year with so much grace. <br />
                I don't just want to be the guy who listens to your goofy jokes...
            </p>
            <h2 class="main-question">
                Will you be my official girlfriend, Skippy? 💍💖
            </h2>
            <p class="sarcastic-footer">
                (I know, I know... 'cringe', but say yes anyway! 🔪)
            </p>

            <button class="yes-btn" on:click={handleYes}>YES, HAWKY! 😍</button>
        {:else}
            <div
                in:scale={{ duration: 800, easing: backOut }}
                class="success-message"
            >
                <h1>YAYYY! 🎉</h1>
                <p>Officially Yours, Skippy! 🦅🦘</p>
                <p class="cringe-confirm">
                    <b>I love u sooooooooo much my baby</b> (Okay, now you can call it cringe 🙄)
                </p>
                <button class="back-home" on:click={navigateHome}
                    >Back to Home 🏠</button
                >
            </div>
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

    .success-message h1 {
        font-size: 4rem;
        color: #ff1493;
        font-family: 'Bubblegum Sans', cursive;
        margin-bottom: 10px;
    }

    .success-message p {
        font-size: 1.5rem;
        color: #555;
        font-weight: bold;
    }

    .cringe-confirm {
        font-size: 0.9rem !important;
        color: #aaa !important;
        font-style: italic;
        margin-top: 20px;
    }

    .yes-btn {
        background: linear-gradient(45deg, #ff1493, #ff69b4);
        padding: 1.5rem 4rem;
        font-size: 1.8rem;
        border-radius: 60px;
        color: white;
        border: none;
        cursor: none;
        box-shadow: 0 15px 30px rgba(255, 20, 147, 0.4);
        transition: transform 0.2s;
        font-family: 'Comic Neue', cursive;
        animation: pulse 1.5s infinite;
    }

    .back-home {
        background: #eee;
        border: none;
        padding: 10px 20px;
        border-radius: 20px;
        margin-top: 30px;
        cursor: none;
    }

    @keyframes pulse {
        0% { transform: scale(1); }
        50% { transform: scale(1.05); }
        100% { transform: scale(1); }
    }

    .custom-cursor {
        width: 36px; /* biroz kattaroq qilish mumkin */
        height: 36px;
        position: fixed;
        top: 0;
        left: 0;
        pointer-events: none;
        z-index: 9999;
        mix-blend-mode: difference; /* yoki screen/multiply sinab ko'ring */
        will-change: transform; /* silliqlik uchun juda muhim! */
        transform: translate(-50%, -50%); /* markazlash */
        transition: transform 0.05s ease-out; /* qo'shimcha silliqlik (ixtiyoriy) */
    }

    .custom-cursor svg {
        width: 100%;
        height: 100%;
        filter: drop-shadow(0 0 6px rgba(255, 105, 180, 0.7));
    }

    .storylane-container {
        max-width: 1000px;
        margin: 0 auto;
        padding: 4rem 2rem;
        text-align: center;
        position: relative;
        z-index: 1;
    }

    h1 {
        font-family: "Bubblegum Sans", cursive;
        font-size: 4rem;
        color: #ff47a3;
        text-shadow: 3px 3px 6px rgba(255, 105, 180, 0.2);
        margin-bottom: 3rem;
        animation: floatTitle 3s ease-in-out infinite;
    }

    .story-card {
        display: flex;
        align-items: center;
        gap: 3rem;
        background: rgba(255, 255, 255, 0.8);
        backdrop-filter: blur(12px);
        border: 2px solid rgba(255, 255, 255, 0.9);
        border-radius: 30px;
        padding: 2.5rem;
        margin-bottom: 4rem;
        box-shadow: 0 15px 40px rgba(255, 105, 180, 0.15);
        transition:
            transform 0.4s ease-out,
            box-shadow 0.4s ease-out;
    }

    .story-card:hover {
        transform: translateY(-10px) scale(1.01);
        box-shadow: 0 20px 50px rgba(255, 105, 180, 0.3);
    }

    .story-card.left-aligned {
        flex-direction: row;
    }

    .story-card.right-aligned {
        flex-direction: row-reverse;
    }

    .story-content {
        flex: 1;
        text-align: left;
    }

    .story-content h2 {
        font-family: "Comic Neue", cursive;
        font-size: 2.5rem;
        color: #8c00b0; /* A slightly deeper, rich purple */
        margin-bottom: 1rem;
    }

    .story-content p {
        font-size: 1.25rem;
        line-height: 1.7;
        color: #555;
    }

    .story-image-wrapper {
        flex: 1;
        display: flex;
        justify-content: center;
        align-items: center;
        padding: 1rem;
    }

    .story-image-wrapper img {
        max-width: 100%;
        max-height: 350px;
        border-radius: 20px;
        box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
        object-fit: cover;
    }

    .final-cta {
        margin-top: 5rem;
        padding: 3rem;
        background: linear-gradient(
            135deg,
            #ffdee9,
            #b5c7ff
        ); /* Soft gradient background */
        border-radius: 25px;
        box-shadow: 0 15px 40px rgba(0, 0, 0, 0.1);
    }

    .final-cta p {
        font-family: "Quicksand", sans-serif;
        font-size: 1.8rem;
        color: #5a3d7b;
        margin-bottom: 2rem;
        font-weight: 700;
    }

    .final-cta button {
        background: linear-gradient(45deg, #ff47a3, #ff8da1);
        border: none;
        border-radius: 50px;
        padding: 1.2rem 2.8rem;
        font-size: 1.5rem;
        color: white;
        cursor: none;
        transition: all 0.3s;
        font-family: "Comic Neue", cursive;
        box-shadow: 0 8px 20px rgba(255, 71, 163, 0.4);
        font-weight: bold;
    }

    .final-cta button:hover {
        transform: translateY(-3px) scale(1.03);
        box-shadow: 0 12px 30px rgba(255, 71, 163, 0.6);
        filter: brightness(1.1);
    }

    /* Keyframes (re-used from previous component) */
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

    @media (max-width: 768px) {
        h1 {
            font-size: 3rem;
            margin-bottom: 2rem;
        }
        .story-card {
            flex-direction: column !important; /* Force column layout on small screens */
            padding: 1.5rem;
            gap: 1.5rem;
        }
        .story-content {
            text-align: center;
        }
        .story-content h2 {
            font-size: 2rem;
        }
        .story-content p {
            font-size: 1.1rem;
        }
        .story-image-wrapper {
            padding: 0;
        }
        .final-cta {
            padding: 2rem;
        }
        .final-cta p {
            font-size: 1.4rem;
        }
        .final-cta button {
            font-size: 1.2rem;
            padding: 1rem 2rem;
        }
    }
</style>
