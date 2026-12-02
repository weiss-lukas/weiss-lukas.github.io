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

<style>
  #queer-reading-map.leaflet-container {
    background: #fff;
  }

  .reading-flag-pin::before {
    content: "";
    position: absolute;
    top: 1px;
    left: 3px;
    width: 20px;
    height: 14px;
    background: linear-gradient(
      to bottom,
      #e40303 0% 16.67%,
      #ff8c00 16.67% 33.33%,
      #ffed00 33.33% 50%,
      #008026 50% 66.67%,
      #004dff 66.67% 83.33%,
      #750787 83.33% 100%
    );
    box-shadow: 0 0 0 1px #333;
  }

  .reading-flag-pin::after {
    content: "";
    position: absolute;
    top: 0;
    bottom: 0;
    left: 2px;
    width: 2px;
    background: #333;
  }
</style>

<div id="queer-reading-map"
     role="region"
     aria-labelledby="queer-reading-heading"
     style="width: 100%; height: clamp(320px, 55vw, 520px); border-radius: 8px;">
</div>

<form id="reading-map-editor" hidden style="margin-top: 1rem;">
  <p>Click the drawing to place a pin. Drag it to adjust the position.</p>

  <p><label>Title <input name="title" required></label></p>
  <p><label>Author <input name="author" required></label></p>
  <p><label>Place <input name="place"></label></p>
  <p><label>Reading status <input name="status"></label></p>
  <p><label>Note <textarea name="note" rows="2"></textarea></label></p>
  <p><label>Book link <input name="url" type="url"></label></p>

  <button type="submit">Copy book entry</button>
  <p id="reading-map-message" role="status"></p>

  <label for="reading-map-yaml">YAML to paste into GitHub</label>
  <textarea id="reading-map-yaml" rows="9" readonly
            style="display: block; width: 100%;"></textarea>
</form>

<details style="margin-top: 1rem;">
  <summary>View the reading list</summary>
  <ul id="queer-reading-list">
    {% for book in site.data.queer_books %}
      <li data-x="{{ book.x | escape }}" data-y="{{ book.y | escape }}">
        <div class="reading-book">
          <strong class="reading-book-title">{{ book.title | escape }}</strong>
          <span class="reading-book-author"> — {{ book.author | escape }}</span>
          {% if book.place or book.status %}
            <div>
              {{ book.place | escape }}{% if book.place and book.status %} · {% endif %}{{ book.status | escape }}
            </div>
          {% endif %}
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
(async () => {
  const mapElement = document.getElementById("queer-reading-map");
  const editor = document.getElementById("reading-map-editor");
  const message = document.getElementById("reading-map-message");
  const output = document.getElementById("reading-map-yaml");
  const isEditing = new URLSearchParams(window.location.search).get("edit") === "1";

  if (!window.L) {
    mapElement.textContent = "The map could not load. The reading list is below.";
    return;
  }

  const drawingUrl = {{ '/assets/img/hand-drawn-map.webp.png' | relative_url | jsonify }};
  const drawing = new Image();
  drawing.src = drawingUrl;

  try {
    await drawing.decode();
  } catch {
    mapElement.textContent = "The map image could not load. The reading list is below.";
    return;
  }

  const width = drawing.naturalWidth;
  const height = drawing.naturalHeight;
  const bounds = L.latLngBounds([0, 0], [height, width]);

  const map = L.map(mapElement, {
    crs: L.CRS.Simple,
    minZoom: -10,
    zoomSnap: 0,
    scrollWheelZoom: false,
    maxBounds: bounds
  });

  L.imageOverlay(drawingUrl, bounds, {
    alt: "Hand-drawn map of book settings"
  }).addTo(map);

  map.fitBounds(bounds, { padding: [8, 8] });

  const prideFlagIcon = L.divIcon({
    className: "reading-flag-pin",
    iconSize: [24, 24],
    iconAnchor: [3, 24],
    popupAnchor: [10, -24],
    tooltipAnchor: [20, -17]
  });

  // Books at the same image position share one pin.
  const locations = new Map();

  for (const entry of document.querySelectorAll("#queer-reading-list li")) {
    const { x, y } = entry.dataset;
    if (!x || !y) continue;

    const horizontal = Number(x);
    const vertical = Number(y);
    const validPosition = [horizontal, vertical].every(
      value => Number.isFinite(value) && value >= 0 && value <= 1
    );
    if (!validPosition) continue;

    const key = `${horizontal},${vertical}`;
    if (!locations.has(key)) {
      locations.set(key, {
        position: [height * (1 - vertical), width * horizontal],
        books: []
      });
    }

    locations.get(key).books.push(entry.querySelector(".reading-book"));
  }

  for (const { position, books } of locations.values()) {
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

    const marker = L.marker(position, { icon: prideFlagIcon })
      .addTo(map)
      .bindTooltip(tooltip)
      .bindPopup(popup);
    marker.getElement().setAttribute("aria-label", labels.join(", "));
  }

  if (!isEditing) return;

  editor.hidden = false;
  let draftPin;

  map.on("click", ({ latlng }) => {
    if (!bounds.contains(latlng)) return;

    if (draftPin) {
      draftPin.setLatLng(latlng);
    } else {
      draftPin = L.marker(latlng, {
        icon: prideFlagIcon,
        draggable: true,
        title: "Draft book pin"
      }).addTo(map);
    }

    message.textContent = "Pin placed. Fill in the book details below.";
  });

  editor.addEventListener("submit", async event => {
    event.preventDefault();

    if (!draftPin || !bounds.contains(draftPin.getLatLng())) {
      message.textContent = "Place the pin inside the drawing first.";
      return;
    }

    const fields = new FormData(editor);
    const title = fields.get("title").trim();
    const author = fields.get("author").trim();

    if (!title || !author) {
      message.textContent = "Enter a title and author.";
      return;
    }

    const { lat, lng } = draftPin.getLatLng();
    const lines = [
      `- title: ${JSON.stringify(title)}`,
      `  author: ${JSON.stringify(author)}`,
      `  x: ${(lng / width).toFixed(6)}`,
      `  y: ${(1 - lat / height).toFixed(6)}`
    ];

    for (const name of ["place", "status", "note", "url"]) {
      const value = fields.get(name).trim();
      if (value) lines.push(`  ${name}: ${JSON.stringify(value)}`);
    }

    output.value = lines.join("\n") + "\n";

    try {
      await navigator.clipboard.writeText(output.value);
      message.textContent = "Copied. Paste the entry into _data/queer_books.yml.";
    } catch {
      output.focus();
      output.select();
      message.textContent = "Copy the selected YAML into _data/queer_books.yml.";
    }
  });
})();
</script>
