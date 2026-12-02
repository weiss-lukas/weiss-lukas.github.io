---
layout: about
title: about
permalink: /
subtitle: 'C.V. Starr Postdoctoral Fellow<br><a href="https://pni.princeton.edu/">Princeton Neuroscience Institute</a><br>& <a href="https://eeb.princeton.edu/">Princeton Ecology & Evolutionary Biology</a>'

profile:
  align: right
  image: lukas-weiss2.jpeg
  image_circular: true

selected_papers: false
social: true

announcements:
  enabled: false
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

<style>
html {
  overflow-x: clip;
}

body {
  --about-banner-height: clamp(140px, 22vw, 320px);
  position: relative;
  isolation: isolate;
}

body::before {
  content: "";
  position: absolute;
  inset: 0 0 auto;
  height: var(--about-banner-height);
  background: url('{{ "/assets/img/Picture1.png" | relative_url }}')
    center / cover no-repeat;
  opacity: 0.35;
  z-index: -1;
  pointer-events: none;
}

#navbar {
  background-color: color-mix(in srgb, var(--global-bg-color) 55%, transparent);
  backdrop-filter: blur(6px);
  opacity: 1;
}

.post-header {
  padding-top: max(0px, calc(var(--about-banner-height) - 5rem));
  margin-bottom: 20px;
}

.profile {
  margin-top: 0;
}

@media (min-width: 992px) {
  .profile {
    margin-top: -28px;
  }
}

.profile img {
  border: none !important;
  border-radius: 50% !important;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  padding: 0 !important;
  box-shadow: none !important;
}

html[data-theme="dark"] body::before {
  display: none;
}

html[data-theme="dark"] #navbar {
  background-color: var(--global-bg-color);
}

html[data-theme="dark"] .post-header {
  padding-top: 0;
}

.social .contact-icons {
  font-size: 2.5rem !important;
}

.social .contact-icons a {
  margin: 0 6px;
}
</style>

I love a good story. Whether it’s a book, a song, a journey, or a scientific investigation, I’m drawn to suspense, a plot twist, and a satisfying resolution.

Over the course of my career, I’ve come to see evolution as the source of some of the best stories. How animals evolve new behaviors can be a beautiful tale of genetic, neural, and morphological change. During my PhD in the [Manzini lab](https://manzinilab.de/) at the Universities of Göttingen and Giessen, I studied how amphibians adapt to life at the [interface between water and land](https://doi.org/10.1007/s00441-020-03377-5), focusing on [metamorphosis](https://doi.org/10.1007/s00441-021-03527-3) and [evolutionary changes in olfactory circuits](https://doi.org/10.1002/cne.24887).

During my postdoc in the [McBride Lab at Princeton](https://mcbridelab.princeton.edu/), I am following the natural history of the dengue mosquito Aedes aegypti. Around 5,000 years ago, it began to specialize on humans, evolving from an ancestor that bit a variety of animals. I study how the anatomy and function of olfactory circuits differ between host-generalist and human-specialist mosquitoes, and how these differences relate to the evolution of host preference.

In my future research, I want to uncover more of the story of how mosquitoes adapted to humans. How did they come to enter our houses and find our water stores to lay their eggs? Did different mosquito species evolve these traits independently? There are still more chapters of this story to uncover.
