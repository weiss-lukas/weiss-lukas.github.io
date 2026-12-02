---
layout: page
title: beyond research
permalink: /beyond_research/
nav: true
nav_order: 4
---

## Music

I sing with the [New York City Gay Men’s Chorus](https://nycgmc.org/).

<div class="row">
  <div class="col-12 col-md-4 mb-3">
    <img src="{{ '/assets/img/chorus.jpg' | relative_url }}"
         alt="Describe the first photo"
         loading="lazy"
         style="width: 100%; aspect-ratio: 4 / 3; object-fit: cover;">
  </div>
  <div class="col-12 col-md-4 mb-3">
    <img src="{{ '/assets/img/sketch.jpg' | relative_url }}"
         alt="Describe the second photo"
         loading="lazy"
         style="width: 100%; aspect-ratio: 4 / 3; object-fit: cover;">
  </div>
  <div class="col-12 col-md-4 mb-3">
    <img src="{{ '/assets/img/church.jpg' | relative_url }}"
         alt="Describe the third photo"
         loading="lazy"
         style="width: 100%; aspect-ratio: 4 / 3; object-fit: cover;">
  </div>
</div>

<h2 id="queer-reading-heading">Queer Reading Map</h2>
<p>Queer literature I’m reading, mapped by where the books are set.</p>

<link rel="stylesheet"
      href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
      integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY="
      crossorigin="anonymous">

<div id="queer-reading-map"
     role="region"
     aria-labelledby="queer-reading-heading"
     style="width: 100%; height: clamp(320px, 55vw, 520px); border-radius: 8px;">
</div>

<details style="margin-top: 1rem;">
  <summary>View the reading list</summary>
  <ul id="queer-reading-list">
    {% for book in site.data.queer_books %}
      <li data-latitude="{{ book.latitude | escape }}"
          data-longitude="{{ book.longitude | escape }}">
        <div class="reading-book">
          <strong class="reading-book-title">{{ book.title | escape }}</strong>
          <span class="reading-book-author"> — {{ book.author | escape }}</span>
          <div>{{ book.place | escape }}{% if book.status %} · {{ book.status | escape }}{% endif %}</div>
          {% if book.note %}<p>{{ book.note | escape }}</p>{% endif %}
          {% if book.url %}<a href="{{ book.url | escape }}">View book</a>{% endif %}
        </div>
      </li>
    {% endfor %}
  </ul>
</details>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"
        integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo="
        crossorigin="anonymous"></script>

<script>
(() => {
  const mapElement = document.getElementById("queer-reading-map");

  if (!window.L) {
    mapElement.hidden = true;
    return;
  }

  const map = L.map(mapElement, { scrollWheelZoom: false }).setView([25, 0], 2);

  L.tileLayer("https://tile.openstreetmap.org/{z}/{x}/{y}.png", {
    maxZoom: 19,
    attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
  }).addTo(map);

  const locations = new Map();

  for (const entry of document.querySelectorAll("#queer-reading-list li")) {
    const { latitude, longitude } = entry.dataset;
    if (!latitude || !longitude) continue;

    const lat = Number(latitude);
    const lng = Number(longitude);
    if (!Number.isFinite(lat) || !Number.isFinite(lng)) continue;
    if (Math.abs(lat) > 90 || Math.abs(lng) > 180) continue;

    const key = `${lat},${lng}`;
    if (!locations.has(key)) {
      locations.set(key, { coordinates: [lat, lng], books: [] });
    }
    locations.get(key).books.push(entry.querySelector(".reading-book"));
  }

  const bounds = [];

  for (const { coordinates, books } of locations.values()) {
    const tooltip = document.createElement("div");
    const popup = document.createElement("div");
    const labels = [];

    for (const book of books) {
      const title = book.querySelector(".reading-book-title").textContent;
      const author = book.querySelector(".reading-book-author").textContent;
      const label = title + author;
      labels.push(label);

      const line = document.createElement("div");
      line.textContent = label;
      tooltip.append(line);

      if (popup.childElementCount) popup.append(document.createElement("hr"));
      popup.append(book.cloneNode(true));
    }

    L.marker(coordinates, { alt: labels.join(", ") })
      .addTo(map)
      .bindTooltip(tooltip)
      .bindPopup(popup);

    bounds.push(coordinates);
  }

  if (bounds.length === 1) {
    map.setView(bounds[0], 5);
  } else if (bounds.length > 1) {
    map.fitBounds(bounds, { padding: [30, 30], maxZoom: 5 });
  }
})();
</script>
