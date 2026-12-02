<h1 align="center">🗺️ Riyadh District Price Map</h1>
<p align="center"><b>An interactive choropleth of Riyadh districts colored by price per square meter, with a price slider and district search.</b><br>خريطة تفاعلية لأحياء الرياض ملونة حسب سعر المتر</p>

<p align="center">
  <a href="https://mawadrezk.github.io/riyadh-map/"><img src="https://img.shields.io/badge/Live_Demo-Open_the_map-1976d2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live demo"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Leaflet-1.9.4-199900?logo=leaflet&logoColor=white" alt="Leaflet">
  <img src="https://img.shields.io/badge/GeoJSON-Districts-4caf50" alt="GeoJSON">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/GitHub_Pages-Deployed-222?logo=github&logoColor=white" alt="GitHub Pages">
</p>

<p align="center"><a href="https://mawadrezk.github.io/riyadh-map/"><img src="preview.svg" alt="Riyadh District Price Map preview" width="100%"></a></p>

> ⚠️ **Demo data.** The price per m² on this map is generated in code for demonstration. It is **not** real market data. Replacing it with a real price dataset is the next step for this project.

## Overview
This project shows how to turn a district boundary layer into a thematic map. Each Riyadh district is colored by a price class, and the user can narrow the map with a price slider or jump to a district by name.

## Features
- 🎨 **Choropleth coloring** in 4 classes: under 2,000, 2,000 to 3,500, 3,500 to 5,000, and over 5,000 SAR per m²
- 🎚️ **Price slider** to show only districts up to a chosen price
- 🔎 **District search** with suggestions (Arabic)
- 💬 **Popup** with the district name and price per m²
- 📍 **My location** button
- 🧭 **Legend** and a reset button
- 📱 Responsive layout

## Tech stack
| Area | Tools |
|---|---|
| Languages | JavaScript, HTML5, CSS3 |
| Map | [Leaflet](https://leafletjs.com/) 1.9.4, OpenStreetMap tiles |
| Data | GeoJSON district boundaries (`riyadh-only.geojson`) |
| Hosting | GitHub Pages |

## Run locally
```bash
git clone https://github.com/mawadrezk/riyadh-map.git
cd riyadh-map
python -m http.server 8000
# open http://localhost:8000
```

## Project structure
```
├── index.html            # map, styles and logic
├── riyadh-only.geojson   # Riyadh district boundaries
└── districts.geojson     # full districts file
```

## Roadmap
- [ ] Load real price data instead of demo values
- [ ] Add district statistics panel
- [ ] Add a data source section

## Author
**Mohamed Kandil**, Survey and GIS Manager, Riyadh. Learning React and the ArcGIS Maps SDK.
[GitHub](https://github.com/mawadrezk) · [LinkedIn](https://www.linkedin.com/in/mohamed-awad-kandiel)
