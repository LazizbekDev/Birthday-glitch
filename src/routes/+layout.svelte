<script lang="ts">
  import { onMount } from 'svelte';
  import gsap from 'gsap';

  let cursor: HTMLDivElement;
  let audio: HTMLAudioElement;
  let isPlaying = false;
  let volume = 0.5;

  onMount(() => {
    // --- KURSOR MANTIQI ---
    const moveCursor = (e: MouseEvent) => {
      gsap.to(cursor, {
        x: e.clientX,
        y: e.clientY,
        duration: 0.2,
        ease: 'power2.out'
      });
    };

    // --- AUTOPLAY MANTIQI ---
    // Brauzerlar cheklovini chetlab o'tish uchun birinchi klikda musiqani boshlaymiz
    const startAudio = () => {
      if (!isPlaying && audio) {
        audio.play().catch(() => console.log("Waiting for user interaction..."));
        isPlaying = true;
        window.removeEventListener('click', startAudio);
      }
    };

    window.addEventListener('mousemove', moveCursor);
    window.addEventListener('click', startAudio);

    return () => {
      window.removeEventListener('mousemove', moveCursor);
      window.removeEventListener('click', startAudio);
    };
  });

  function toggleMusic() {
    if (isPlaying) {
      audio.pause();
    } else {
      audio.play();
    }
    isPlaying = !isPlaying;
  }
</script>

<div class="custom-cursor" bind:this={cursor}>
  <svg viewBox="0 0 24 24">
    <path fill="#ff69b4" d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
  </svg>
</div>

<audio bind:this={audio} src="./sparks.mp3" loop bind:volume></audio>

<button class="music-player" on:click|stopPropagation={toggleMusic} class:active={isPlaying}>
  <div class="sound-wave">
    <div class="bar"></div>
    <div class="bar"></div>
    <div class="bar"></div>
  </div>
  <span class="music-text">{isPlaying ? "Playing for Skippy 🌸" : "Music Paused"}</span>
</button>

<slot />

<style>
  :global(body) {
    margin: 0;
    overflow-x: hidden;
    cursor: none !important;
    background: #fff5f8;
  }

  /* CURSOR STYLES */
  .custom-cursor {
    position: fixed;
    top: 0;
    left: 0;
    width: 30px;
    height: 30px;
    pointer-events: none;
    z-index: 9999;
    transform: translate(-50%, -50%);
    /* mix-blend-mode olib tashlandi, chunki pushti rang ko'rinishi kerak */
  }

  .custom-cursor svg {
    width: 100%;
    height: 100%;
    filter: drop-shadow(0 0 5px rgba(255, 105, 180, 0.5));
  }

  /* MUSIC PLAYER STYLES */
  .music-player {
    position: fixed;
    bottom: 25px;
    right: 25px;
    z-index: 1000;
    background: rgba(255, 255, 255, 0.7);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 182, 193, 0.5);
    padding: 10px 18px;
    border-radius: 50px;
    display: flex;
    align-items: center;
    gap: 10px;
    cursor: none; /* Layout cursor'i ishlashi uchun */
    box-shadow: 0 8px 20px rgba(255, 105, 180, 0.15);
    transition: all 0.3s ease;
  }

  .music-player:hover {
    transform: translateY(-5px);
    background: white;
  }

  .sound-wave {
    display: flex;
    align-items: flex-end;
    gap: 2px;
    height: 14px;
  }

  .bar {
    width: 3px;
    height: 4px;
    background: #ff69b4;
    border-radius: 2px;
    transition: height 0.3s ease;
  }

  .active .bar {
    animation: wave 0.6s ease infinite alternate;
  }

  .active .bar:nth-child(2) { animation-delay: 0.2s; }
  .active .bar:nth-child(3) { animation-delay: 0.4s; }

  @keyframes wave {
    from { height: 4px; }
    to { height: 14px; }
  }

  .music-text {
    font-family: 'Quicksand', sans-serif;
    font-size: 0.8rem;
    color: #ff1493;
    font-weight: 600;
  }
</style>