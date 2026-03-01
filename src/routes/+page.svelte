<script lang="ts">
  import { onMount, onDestroy } from "svelte";
  import gsap from "gsap";
  import { fly, fade, scale } from "svelte/transition";
  import { backOut } from "svelte/easing";
  import { goto } from "$app/navigation";

  // --- SOZLAMALAR ---
  const birthDate = new Date("2004-03-02T00:00:00");
  const targetDate = new Date("2026-03-02T00:00:00"); // Ochilish vaqti

  let now = new Date();
  let isLocked = true;
  let timerId: any;

  // Countdown (Qulflash uchun)
  let cd = { d: 0, h: 0, m: 0, s: 0 };

  // Yosh hisoblagichi (JC uchun)
  let age = { y: 0, m: 0, d: 0 };

  let greeting = "";
  const fullGreeting =
    "Hey You Know What! I know you're gonna say this is \"cringe, cringe, cringe\" but you're honestly the most adorable (and goofy) human I've ever met! 💖";
  let charIndex = 0;
  let typingStarted = false;

  function update() {
    now = new Date();
    isLocked = now < targetDate;

    if (isLocked) {
      const diff = targetDate.getTime() - now.getTime();
      cd.d = Math.floor(diff / (1000 * 60 * 60 * 24));
      cd.h = Math.floor((diff / (1000 * 60 * 60)) % 24);
      cd.m = Math.floor((diff / (1000 * 60)) % 60);
      cd.s = Math.floor((diff / 1000) % 60);
    } else {
      // Yoshni hisoblash
      let years = now.getFullYear() - birthDate.getFullYear();
      let months = now.getMonth() - birthDate.getMonth();
      let days = now.getDate() - birthDate.getDate();

      if (months < 0 || (months === 0 && days < 0)) {
        years--;
        months += 12;
      }
      if (days < 0) {
        const lastMonth = new Date(now.getFullYear(), now.getMonth(), 0);
        days += lastMonth.getDate();
        months--;
      }
      age.y = years;
      age.m = months;
      age.d = days;

      // Typing effektini faqat bir marta boshlash
      if (!typingStarted) {
        typingStarted = true;
        startTyping();
      }
    }
  }

  function startTyping() {
    const type = () => {
      if (charIndex < fullGreeting.length) {
        greeting += fullGreeting[charIndex];
        charIndex++;
        setTimeout(type, 50);
      }
    };
    setTimeout(type, 1000);
  }

  onMount(() => {
    gsap.set("body", { opacity: 1 });

    update();
    timerId = setInterval(update, 1000);

    // Floating elements logic
    const createFloating = () => {
      const el = document.createElement("div");
      el.className = "floating";
      el.textContent = ["💖", "✨", "🌸", "💫", "💕"][
        Math.floor(Math.random() * 5)
      ];
      el.style.left = Math.random() * 100 + "vw";
      el.style.top = "110vh";
      document.body.appendChild(el);
      gsap.to(el, {
        y: -1200,
        x: Math.random() * 200 - 100,
        rotation: 360,
        duration: 8,
        opacity: 0,
        onComplete: () => el.remove(),
      });
    };
    const floatInterval = setInterval(createFloating, 1500);
    return () => {
      clearInterval(timerId);
      clearInterval(floatInterval);
    };
  });

  function goToCauses() {
    gsap.to(".container", {
      opacity: 0,
      scale: 0.9,
      duration: 0.8,
      onComplete: () => {
        goto("/causes");
      },
    });
  }
</script>

{#if isLocked}
  <div class="lock-screen" out:fade>
    <div class="lock-box">
      <h2>Patience, Skippy... 🤫</h2>
      <div class="counter">
        <div class="unit">
          <span>{cd.d}</span>
          <p>Days</p>
        </div>
        <div class="unit">
          <span>{cd.h}</span>
          <p>Hours</p>
        </div>
        <div class="unit">
          <span>{cd.m}</span>
          <p>Mins</p>
        </div>
        <div class="unit">
          <span>{cd.s}</span>
          <p>Secs</p>
        </div>
      </div>
      <p class="note">Something "cringe" is coming on 02.03.2026 🦅</p>
    </div>
  </div>
{:else}
  <div class="container" in:scale={{ duration: 1000, easing: backOut }}>
    <h1 in:fly={{ y: -50, duration: 1000 }}>Happy Birthday, JC! 🎂✨</h1>

    <div class="age-tracker" in:fade={{ delay: 500 }}>
      <div class="age-card"><span>{age.y}</span> Years</div>
      <div class="age-card"><span>{age.m}</span> Months</div>
      <div class="age-card"><span>{age.d}</span> Days</div>
    </div>

    <div class="greeting">{greeting}</div>

    <button
      class="cta-button"
      on:click={goToCauses}
      in:fly={{ y: 20, delay: 1500 }}
    >
      Click to Enter, Skippy! 🚀
    </button>
  </div>
{/if}

<style>
  :global(body) {
    margin: 0;
    overflow-x: hidden;
    background: #fff5f8;
  }

  .lock-screen,
  .container {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 2rem;
    background: linear-gradient(135deg, #f9e1e8, #e0f7fa);
  }

  /* Countdown Styles */
  .lock-box h2 {
    font-family: "Comic Neue", cursive;
    color: #ff69b4;
    font-size: 2.5rem;
  }
  .counter {
    display: flex;
    gap: 1rem;
    margin: 2rem 0;
  }
  .unit {
    background: white;
    padding: 1rem;
    border-radius: 15px;
    min-width: 70px;
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
  }
  .unit span {
    font-size: 2rem;
    font-weight: bold;
    color: #ff1493;
  }

  /* Age Tracker Styles */
  .age-tracker {
    display: flex;
    gap: 1rem;
    margin-bottom: 2rem;
  }
  .age-card {
    background: rgba(255, 255, 255, 0.8);
    padding: 0.8rem 1.5rem;
    border-radius: 50px;
    border: 1px solid #ffb6c1;
    font-weight: bold;
    color: #555;
  }
  .age-card span {
    color: #ff1493;
    font-size: 1.2rem;
  }

  h1 {
    font-size: 4rem;
    color: #ff69b4;
    margin-bottom: 1rem;
    font-family: "Bubblegum Sans", cursive;
  }
  .greeting {
    font-size: 1.5rem;
    max-width: 650px;
    line-height: 1.5;
    color: #444;
    min-height: 5rem;
    margin: 1.5rem 0;
    font-family: "Quicksand", sans-serif;
  }

  .cta-button {
    padding: 1.2rem 3rem;
    font-size: 1.5rem;
    background: linear-gradient(45deg, #ff69b4, #ff8cab);
    color: white;
    border: none;
    border-radius: 50px;
    cursor: pointer;
    box-shadow: 0 8px 20px rgba(255, 105, 180, 0.4);
    font-family: "Comic Neue", cursive;
    transition: transform 0.3s ease;
  }

  .cta-button:hover {
    transform: scale(1.1);
  }

  :global(.floating) {
    position: fixed;
    pointer-events: none;
    z-index: 1;
    font-size: 1.5rem;
  }

  @media (max-width: 600px) {
    h1 {
      font-size: 2.5rem;
    }
    .age-tracker {
      flex-direction: column;
      gap: 0.5rem;
    }
    .counter {
      gap: 0.5rem;
    }
  }
</style>
