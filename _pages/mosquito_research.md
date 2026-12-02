---
layout: page
title: mosquito research
permalink: /mosquito-research/
nav: true
nav_order: 3
---

<style>
html {
  overflow-x: clip;
}

.post-header .post-title {
  display: none;
}

.mosquito-hero {
  position: relative;
  isolation: isolate;
  width: 100vw;
  height: clamp(180px, 24vw, 320px);
  margin-inline: calc(50% - 50vw);
  margin-bottom: 2rem;
  display: grid;
  place-items: center;
  overflow: hidden;
  background: #000;
  color: #fff;
}

.mosquito-video-grid,
.mosquito-hero::after {
  position: absolute;
  inset: 0;
}

.mosquito-video-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  grid-template-rows: minmax(0, 1fr);
}

.mosquito-video-grid video {
  display: block;
  width: 100%;
  height: 100%;
  min-height: 0;
  object-fit: contain;
}

.mosquito-hero::after {
  content: "";
  background: rgba(0, 0, 0, 0.42);
  pointer-events: none;
}

.mosquito-hero h1,
.mosquito-hero button {
  z-index: 1;
  color: #fff;
}

.mosquito-hero h1 {
  position: relative;
  margin: 0;
  padding: 1rem;
  text-align: center;
  font-size: clamp(2rem, 5vw, 4rem);
}

.mosquito-hero button {
  position: absolute;
  right: 1rem;
  bottom: 1rem;
  padding: 0.4rem 0.75rem;
  border: 1px solid #fff;
  border-radius: 0.25rem;
  background: rgba(0, 0, 0, 0.6);
}

.mosquito-image-banner {
  width: 100vw;
  margin: 3rem calc(50% - 50vw);
}

.mosquito-image-banner img {
  display: block;
  width: 100%;
  height: auto;
}
</style>

<section class="mosquito-hero">
  <div class="mosquito-video-grid" aria-hidden="true">
    <video muted loop playsinline preload="metadata">
      <source src="{{ '/assets/video/soil.mp4' | relative_url }}" type="video/mp4">
    </video>
    <video muted loop playsinline preload="metadata">
      <source src="{{ '/assets/video/poop.mp4' | relative_url }}" type="video/mp4">
    </video>
    <video muted loop playsinline preload="metadata">
      <source src="{{ '/assets/video/flower.mp4' | relative_url }}" type="video/mp4">
    </video>
  </div>

  <h1>odor blend encoding</h1>
  <button id="mosquito-video-toggle" type="button">Play background videos</button>
</section>




During my postdoc, I am following the natural history of the dengue mosquito Aedes aegypti. Around 5,000 years ago, it began to specialize on humans, evolving from an ancestor that bit a variety of animals. I study how the anatomy and function of olfactory circuits differ between host-generalist and human-specialist mosquitoes, and how these differences relate to the evolution of host preference.






<figure class="mosquito-image-banner">
  <img src="{{ '/assets/img/transgenics.jpg' | relative_url }}"
       alt="Describe what the image shows"
       loading="lazy"
       decoding="async">
</figure>

<script>
(() => {
  const videos = [...document.querySelectorAll(".mosquito-video-grid video")];
  const toggle = document.getElementById("mosquito-video-toggle");

  function updateButton() {
    toggle.textContent = videos.some(video => !video.paused)
      ? "Pause background videos"
      : "Play background videos";
  }

  function playVideos() {
    for (const video of videos) {
      video.playbackRate = 2;
      video.play().catch(updateButton);
    }
  }

  videos.forEach((video, index) => {
    video.muted = true;
    video.defaultPlaybackRate = 2;
    video.addEventListener("play", updateButton);
    video.addEventListener("pause", updateButton);

    if (index === 0) return;

    function setStartingPosition() {
      if (Number.isFinite(video.duration) && video.duration > 0) {
        video.currentTime = video.duration * index / videos.length;
      }
    }

    if (video.readyState >= 1) {
      setStartingPosition();
    } else {
      video.addEventListener("loadedmetadata", setStartingPosition, { once: true });
    }
  });

  toggle.addEventListener("click", () => {
    if (videos.some(video => !video.paused)) {
      videos.forEach(video => video.pause());
    } else {
      playVideos();
    }
  });

  if (!window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
    playVideos();
  }
})();
</script>
