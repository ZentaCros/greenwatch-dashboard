<div align="center">

# GreenWatch Dashboard

**Interactive LULC change detection dashboard for Punjab, Pakistan (2018-2026)**

[![Live Demo](https://img.shields.io/badge/Live-greenwatch--dashboard.vercel.app-d9541e?style=for-the-badge&logo=vercel&logoColor=white)](https://greenwatch-dashboard.vercel.app)

![Leaflet.js](https://img.shields.io/badge/Leaflet.js-1b2230?style=flat-square&logo=leaflet&logoColor=ff7a45)
![Chart.js](https://img.shields.io/badge/Chart.js-1b2230?style=flat-square&logo=chartdotjs&logoColor=ff7a45)
![JavaScript](https://img.shields.io/badge/JavaScript-1b2230?style=flat-square&logo=javascript&logoColor=ff7a45)
![Model](https://img.shields.io/badge/Model-Prithvi--EO_2.0-1b2230?style=flat-square&labelColor=d9541e)
![License](https://img.shields.io/badge/License-MIT-1b2230?style=flat-square&labelColor=d9541e)

Built with Leaflet.js and Chart.js · Powered by Prithvi-EO 2.0 predictions

</div>

<a href="https://greenwatch-dashboard.vercel.app"><img src="docs/screenshot.jpg" alt="GreenWatch dashboard showing the Lahore land-cover map and change statistics" width="100%"></a>

## What is this?

An interactive web dashboard that visualizes land use/land cover (LULC) maps and change detection results for **Lahore** and **Gujranwala**, Punjab, Pakistan. All predictions come from the **NASA/IBM Prithvi-EO 2.0** foundation model, fine-tuned on Sentinel-2 imagery.

### Features

| Feature | What it does |
|:--|:--|
| **City toggle** | Switch between Lahore and Gujranwala |
| **Year selector** | View LULC maps for 2018, 2021, and 2026 |
| **Change detection stats** | Built-up expansion, vegetation loss, area comparisons |
| **Donut & bar charts** | Land use distribution and area comparison across years |
| **Model performance panel** | Full-city metrics, patch-level metrics, LoRA ablation results |
| **Vegetation change** | Side-by-side 2018 vs 2026 comparison showing what 2018 vegetation became by 2026 |
| **Opacity controls** | Adjust overlay transparency for satellite basemap inspection |

### LULC Classes

| Class | Color |
|-------|-------|
| Vegetation | 🟩 Green |
| Built-up | 🟥 Red |
| Cropland | 🟨 Yellow |
| Water | 🟦 Blue |
| Barren | 🟫 Brown |

## Run Locally

```bash
cd webapp
python -m http.server 8000
# Open http://localhost:8000
```

## Related

This dashboard is part of a larger research project benchmarking foundation models for land cover mapping:

> **[prithvi-lulc-punjab](https://github.com/ZentaCros/prithvi-lulc-punjab)**: Training code, evaluation scripts, and full results
>
> Paper: *"Parameter-Efficient Adaptation of an Earth Observation Foundation Model for Land Cover Mapping: Hybrid LoRA Fine-Tuning Evaluated on Sentinel-2 Imagery in Punjab, Pakistan"* (manuscript)

## License

MIT

<sub>Author: Muhammad Hamza Azeem ([@ZentaCros](https://github.com/ZentaCros))</sub>
