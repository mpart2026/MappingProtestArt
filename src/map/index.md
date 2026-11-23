---
title: "Map"
toc: false
---

<style>
.map-container {
  position: relative;
  width: 100%;
  margin-bottom: 3rem;
  z-index: 100;
}

.info-button {
  position: absolute;
  top: 0;
  right: 0;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: none;
  background: #d0cdc6;
  color: #0f0f0f;
  font-weight: bold;
  cursor: pointer;
  font-size: 1.3rem;
  z-index: 100;
}

.info-tooltip {
  position: absolute;
  top: 36px;
  right: 0;
  width: 320px;
  max-width: 90vw;
  background: #f8f7f4;
  border: 1px solid #d0cdc6;
  border-radius: 6px;
  padding: 1rem;
  font-size: 0.875rem;
  line-height: 1.6;
  color: #444;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.2s ease;
  z-index: 100;
}

.info-button:hover + .info-tooltip,
.info-tooltip:hover {
  opacity: 1;
  visibility: visible;
}

.info-tooltip h4 {
  margin: 0 0 0.5rem;
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: #888;
  font-weight: 600;
}

.info-tooltip p:last-child {
  margin-bottom: 0;
}

.popup-scroll {
  max-height: 250px;
  overflow-y: auto;
}

.filter-row {
  display: flex;
  align-items: center;
  gap: 2rem;
  margin-bottom: 1rem;
  flex-wrap: wrap;
}

.filter-box {
  display: flex;
  align-items: center;
  gap: .6rem;
}

.filter-box label {
  font-weight: bold;
  margin-right: 12px;
  white-space: nowrap;
}

.filter-select {
  width: 220px;
  padding: .5rem .75rem;
  border: 1px solid #0066cc;
  border-radius: 8px;
  background: white;
  color: #0066cc;
}

#visual-tag-box {
  display: none;
}

#map-container {
  width: 100%;
  height: 600px;
  margin-bottom: 1rem;
  position: relative;
  z-index: 1;
}

.artwork-count {
  position: absolute;
  bottom: 25px;
  left: 10px;
  z-index: 1000;
  background: rgba(255, 255, 255, 0.95);
  padding: 7px 12px;
  border-radius: 6px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.2);
  font-size: 14px;
  font-weight: 600;
  color: #333;
  pointer-events: none;
}

</style>

<h1> Map </h1>
<br>

<div class="map-container">
  <button class="info-button"><i>i</i></button>

  <div class="info-tooltip">
  <h4>Map Navigation</h4>
  <p>Browse by theme.  For selected theme, browse by Visual Tag. Click on a map marker to view details about an artwork</p>
  </div>
  <div id="map-container"></div>
</div>

<!-- <div class="filter-box">
  <label for="theme-select">Browse by Theme:</label>
  <select id="theme-select" class="filter-select">
    <option value="__all__">All</option>
  </select>
</div>

<div class="filter-box" id="visual-tag-box">
  <label for="tag-select">Browse by Visual Tag:</label>
  <select id="tag-select" class="filter-select">
    <option value="__all__">All</option>
  </select>
</div> -->

```js
import * as L from "https://cdn.skypack.dev/leaflet@1.9.4";

// Add Leaflet CSS
const link = document.createElement("link");
link.rel = "stylesheet";
link.href = "https://unpkg.com/leaflet@1.9.4/dist/leaflet.css";
document.head.appendChild(link);

const data = await FileAttachment("../data/artwork.csv").csv({ typed: true });

const themes = [...new Set(data.map(row => row.Theme).filter(Boolean))].sort();

// Grab the HTML elements already defined above
// const themeSelect = document.querySelector("#theme-select");
// const tagSelect = document.querySelector("#tag-select");
// const visualTagBox = document.querySelector("#visual-tag-box");
// const mapContainer = document.querySelector("#map-container");

const mapContainer = document.querySelector("#map-container");

// Artwork count display
const artworkCount = document.createElement("div");
artworkCount.className = "artwork-count";
mapContainer.parentNode.appendChild(artworkCount);

// Create filter row
const filterRow = document.createElement("div");
filterRow.className = "filter-row";

// Theme box
const themeBox = document.createElement("div");
themeBox.className = "filter-box";

const themeLabel = document.createElement("label");
themeLabel.textContent = "Browse by Theme:";
themeLabel.htmlFor = "theme-select";

const themeSelect = document.createElement("select");
themeSelect.id = "theme-select";
themeSelect.className = "filter-select";

themeSelect.innerHTML = `
<option value="__all__">All</option>
`;

// Visual Tag box
const visualTagBox = document.createElement("div");
visualTagBox.className = "filter-box";
visualTagBox.id = "visual-tag-box";
visualTagBox.style.display = "none";

const tagLabel = document.createElement("label");
tagLabel.textContent = "Browse by Visual Tag:";
tagLabel.htmlFor = "tag-select";

const tagSelect = document.createElement("select");
tagSelect.id = "tag-select";
tagSelect.className = "filter-select";

tagSelect.innerHTML = `
<option value="__all__">All</option>
`;

themeBox.append(themeLabel, themeSelect);
visualTagBox.append(tagLabel, tagSelect);

filterRow.append(themeBox, visualTagBox);

// Insert filters immediately before the map
mapContainer.parentNode.insertBefore(filterRow, mapContainer);

// Populate the theme dropdown
themes.forEach(theme => {
  const opt = document.createElement("option");
  opt.value = theme;
  opt.textContent = theme;
  themeSelect.appendChild(opt);
});

// State
let markers = [];

// Load custom icon
const iconUrl = await FileAttachment("../img/marker-icon.png").url();
const customIcon = L.icon({
  iconUrl: iconUrl,
  iconSize: [20, 23],
  iconAnchor: [12, 31],
  popupAnchor: [0, -34]
});

// Initialize map
const map = L.map(mapContainer, {
  worldCopyJump: false,
  maxBounds: [[-90, -180], [90, 180]],
  maxBoundsViscosity: 1.0,
  minZoom: 2
}).setView([40, -95], 4);

L.tileLayer('https://{s}.tile.openstreetmap.de/{z}/{x}/{y}.png', {
  attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
  maxZoom: 18
}).addTo(map);

// Rebuild the visual tag dropdown options based on the current theme selection
function refreshTagOptions() {
  const activeTheme = themeSelect.value;

  const subset = activeTheme === "__all__"
    ? data
    : data.filter(row => row.Theme === activeTheme);

  const allTags = subset.flatMap(row =>
    row['Visualtags'] ? row['Visualtags'].split(',').map(t => t.trim()).filter(Boolean) : []
  );
  const uniqueTags = [...new Set(allTags)].sort();

  // Clear existing options except "All"
  tagSelect.innerHTML = '<option value="__all__">All</option>';
  uniqueTags.forEach(tag => {
    const opt = document.createElement("option");
    opt.value = tag;
    opt.textContent = tag;
    tagSelect.appendChild(opt);
  });

  // Show/hide the visual tag box depending on whether a theme is selected
  visualTagBox.style.display = activeTheme === "__all__" ? "none" : "block";
  tagSelect.value = "__all__";
}

// Redraw markers on the map based on current filter selections
function updateMap() {
  markers.forEach(marker => map.removeLayer(marker));
  markers = [];

  const activeTheme = themeSelect.value;
  const activeTag = tagSelect.value;

  let filteredData = data;
  if (activeTheme !== "__all__") {
    filteredData = filteredData.filter(row => row.Theme === activeTheme);
  }
  if (activeTag !== "__all__") {
    filteredData = filteredData.filter(row => {
      const tags = row['Visualtags'] ? row['Visualtags'].split(',').map(t => t.trim()) : [];
      return tags.includes(activeTag);
    });
  }

  filteredData.forEach(row => {
    const lat = parseFloat(row.Latitude);
    const lng = parseFloat(row.Longitude);
    if (isNaN(lat) || isNaN(lng)) return;

    const popupContent = `
      <div class="popup-scroll">
        <div style="max-width: 300px; padding-top:12px;">
          <h3 style="margin-top: 0;">${row.Title || 'Untitled'}</h3>
          ${row.Creator ? `<p style="margin: 0;"><strong>Creator:</strong> ${row.Creator}</p>` : ''}
          ${row['Creation Year'] ? `<p style="margin: 0;"><strong>Year:</strong> ${row['Creation Year']}</p>` : ''}
          ${row.Year ? `<p style="margin: 0;"><strong>Year:</strong> ${row.Year}</p>` : ''}
          ${row.Medium ? `<p style="margin: 0;"><strong>Medium:</strong> ${row.Medium}</p>` : ''}
          ${row.Theme ? `<p style="margin: 0;"><strong>Theme:</strong> ${row.Theme}</p>` : ''}
          ${(row.Location || row.Country) ? `<p style="margin: 0;"><strong>Location:</strong> ${[row.Location, row.Country].filter(Boolean).join(', ')}</p>` : ''}
          ${row.Description ? `<p style="margin: 0;">${row.Description}</p>` : ''}
          ${row['Visualtags'] ? `<p style="margin: 0;"><strong>Tags:</strong> ${row['Visualtags']}</p>` : ''}
          ${row['InfoURL'] ? `<p style="margin: 0;"><a href="${row['InfoURL']}" class="more-info-link" target="_blank">More Info</a></p>` : ''}
        </div>
      </div>
    `;

    const marker = L.marker([lat, lng], { icon: customIcon }).addTo(map);
    marker.bindPopup(popupContent);

    // Attach the external-link warning once the popup opens
    marker.on("popupopen", () => {
      const popupEl = marker.getPopup().getElement();
      const moreInfoLink = popupEl?.querySelector(".more-info-link");
      
      if (moreInfoLink) {
        moreInfoLink.addEventListener("click", (e) => {
          e.preventDefault();
          const url = moreInfoLink.getAttribute("href");
          const confirmed = window.confirm(
            "You are about to leave this site and visit an external website:\n\n" + url + "\n\nDo you want to continue?"
          );
          if (confirmed) {
            window.open(url, "_blank", "noopener,noreferrer");
          }
        });
      }
    });
    
    markers.push(marker);
  });

// Update artwork count based on artworks with valid coordinates
  artworkCount.textContent = `Total Artwork(s): ${markers.length}`;

  if (markers.length > 0) {
    const validCoords = filteredData
      .filter(row => !isNaN(parseFloat(row.Latitude)) && !isNaN(parseFloat(row.Longitude)))
      .map(row => [parseFloat(row.Latitude), parseFloat(row.Longitude)]);
    if (validCoords.length > 0) {
      map.fitBounds(L.latLngBounds(validCoords), { padding: [50, 50] });
    }
  }
}

// Wire up event listeners directly
themeSelect.addEventListener("change", () => {
  refreshTagOptions();
  updateMap();
});

tagSelect.addEventListener("change", () => {
  updateMap();
});

// Initial render
refreshTagOptions();
updateMap();
```