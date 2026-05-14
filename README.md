# Ukraine DeepStateMap + Project Owl UAControlMap Frontlines

## Overview

This repository contains an **interactive Kepler.gl-based geospatial visualization** combining frontline and territorial control data from:

- **DeepStateMap**
- **Project Owl – UAControlMap**

covering the ongoing war in Ukraine.

The objective of this project is to support **OSINT research and comparative spatial analysis** by visualizing and comparing multiple openly available frontline datasets within a single interactive environment.

The map enables exploration of:

- frontline alignment and divergence between sources  
- territorial control estimates  
- spatial evolution of conflict zones  
- comparative OSINT mapping methodologies  

The result is a **multi-source geospatial analytical map** designed for research, visualization, and exploratory analysis.

---

## Live Map

Access the interactive visualization here:

👉 https://lazar-bit.github.io/ukraine_deepstatemap_uacontrolmap_frontlines/deepstatemap_projectowl_frontlines.html

> **Note:** The visualization is optimized for desktop browsers. Due to WebGL rendering constraints, performance on mobile devices may be limited.

---

## Features

- **Dual frontline dataset integration**
  - DeepStateMap frontline geometry
  - Project Owl UAControlMap frontline geometry

- **Comparative spatial analysis**
  - Overlay multiple territorial control datasets
  - Identify spatial discrepancies and overlaps

- **Interactive exploration**
  - Zoom, pan, and layer toggling
  - Dynamic visualization of frontline structures

- **High-resolution geospatial rendering**
  - Polygon and line-based visualization
  - WebGL-accelerated rendering pipeline

- **Desktop-optimized analytical environment**
  - Designed primarily for research and OSINT workflows

---

## Data Sources

### DeepStateMap

DeepStateMap is an open-source OSINT platform tracking territorial control and frontline developments in Ukraine.

- Frontline updates
- Territorial control mapping
- Community-driven geospatial analysis

🔗 https://deepstatemap.live/

---

### Project Owl – UAControlMap

UAControlMap is an open-source conflict mapping project maintained by Project Owl, providing regularly updated territorial control and frontline datasets.

- Territorial control visualization
- Comparative conflict mapping
- OSINT geospatial data

🔗 https://uacontrolmap.com/

---

## Usage

### Web Access

Simply open the live map:

- https://lazar-bit.github.io/ukraine_deepstatemap_uacontrolmap_frontlines/deepstatemap_projectowl_frontlines.html

No installation or setup required.

---

### Local Usage

To run locally:

```bash
git clone https://github.com/lazar-bit/ukraine_deepstatemap_uacontrolmap_frontlines.git
cd ukraine_deepstatemap_uacontrolmap_frontlines
```

Then open:

`deepstatemap_projectowl_frontlines.html`

in a modern browser (Chrome recommended).

---

## Technical Notes

- **Visualization engine:** Kepler.gl  
- **Rendering stack:** WebGL (deck.gl + Mapbox GL JS)  
- **Hosting:** GitHub Pages  
- **Data format:** Preprocessed GeoJSON  
- **Map type:** Multi-source frontline comparison dashboard  

---

## Performance Considerations

Due to dataset scale and rendering complexity:

- Initial loading may take time  
- High memory usage in browser is expected  
- Performance depends on GPU/WebGL support  

### Recommended setup

- Desktop browser (Chrome or Firefox)  
- Hardware acceleration enabled  

---

## Limitations

- Frontline geometries reflect OSINT-based interpretations and may differ between sources  
- Territorial control estimates are inherently dynamic and subject to rapid change  
- Spatial discrepancies between datasets may result from differing methodologies, update frequencies, or source validation standards  

---

## Disclaimer

This project is intended strictly for academic, OSINT, and research purposes.

The visualization does not provide operational intelligence and should not be interpreted as an authoritative representation of battlefield conditions. All datasets originate from publicly available OSINT sources.

---

## Acknowledgements

- DeepStateMap community for frontline geospatial tracking  
- Project Owl / UAControlMap contributors for open-source conflict mapping  
- Kepler.gl / Uber for open-source geospatial visualization tools  
