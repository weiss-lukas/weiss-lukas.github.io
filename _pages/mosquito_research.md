---
layout: page
title: mosquito research
permalink: /mosquito-research/
nav: true
nav_order: 3
---

<style>
.mosquito-hero {
  position: relative;
  width: 100vw;
  margin-inline: calc(50% - 50vw);
  min-height: clamp(180px, 24vw, 320px);
  display: grid;
  place-items: center;
  overflow: hidden;
  margin-bottom: 2rem;
  background: #202820;
  color: white;
}

html {
  overflow-x: clip;
}

.mosquito-hero video,
.mosquito-hero::after {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}

.mosquito-hero video {
  object-fit: contain;
}

.mosquito-hero::after {
  content: "";
  background: rgba(0, 0, 0, 0.42);
  pointer-events: none;
}

.mosquito-hero h1,
.mosquito-hero button {
  position: relative;
  z-index: 1;
  color: white;
}

.mosquito-hero h1 {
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
  border: 1px solid white;
  border-radius: 0.25rem;
  background: rgba(0, 0, 0, 0.6);
}
</style>

<section class="mosquito-hero">
  <video id="mosquito-video" muted loop playsinline preload="metadata"
         aria-hidden="true">
    <source src="{{ '/assets/video/flower.mp4' | relative_url }}"
            type="video/mp4">
  </video>

  <h1>Mosquito Research</h1>
  <button id="mosquito-video-toggle" type="button">Play background video</button>
</section>

During my postdoc, I am following the natural history of the dengue mosquito Aedes aegypti. Around 5,000 years ago, it began to specialize on humans, evolving from an ancestor that bit a variety of animals. I study how the anatomy and function of olfactory circuits differ between host-generalist and human-specialist mosquitoes, and how these differences relate to the evolution of host preference.

<script>
  const video = document.getElementById("mosquito-video");
  const toggle = document.getElementById("mosquito-video-toggle");

  function updateButton() {
    toggle.textContent = video.paused
      ? "Play background video"
      : "Pause background video";
  }

  video.addEventListener("play", updateButton);
  video.addEventListener("pause", updateButton);

  toggle.addEventListener("click", () => {
    if (video.paused) {
      video.play().catch(updateButton);
    } else {
      video.pause();
    }
  });

  if (!window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
    video.play().catch(updateButton);
  }
</script>
