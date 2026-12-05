# Solar System Planet Data Table

A single-file, responsive **Solar System Planet Data Table** built with semantic HTML5 and pure CSS—designed as a dark, navy-and-blue astronomy telemetry dashboard with zero external libraries or frameworks.

## Features

- **Complete 8-Planet Dataset**: Displays Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, and Neptune ordered by mean distance from the Sun.
- **Proper Semantic Table Structure**: Built with `<table>`, `<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, `<tr>`, `<th scope="col|row">`, and `<td>`.
- **Planetary Metrics**:
  - Planet Name & Classification
  - Mass (`10²⁴ kg`)
  - Diameter (`km`)
  - Density (`kg/m³`)
  - Gravity (`m/s²`)
  - Day Length (`hours`)
  - Distance from Sun (`10⁶ km`)
  - Confirmed Moons
- **Dark Space UI**: Deep navy background, subtle CSS starlight gradients, glowing cyan-blue accents, CSS planet orbs, and tabular monospace numeric alignment.
- **Interactive & Responsive**: Row hover highlights, a sticky first column (`Planet`) during horizontal scrolling on smaller screens, keyboard-scrollable table region, and `prefers-reduced-motion` support.

## Project Structure

```text
.
├── index.html   # Complete self-contained HTML + CSS dashboard
└── README.md    # Project documentation
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/georgybenoy/structured-planet-data.git
   ```
2. Open `index.html` directly in any modern web browser. No build step or server is required.

## Data Reference

Planetary values are based on the **NASA Goddard Space Flight Center Planetary Fact Sheet** (solar day lengths in Earth hours; gas and ice giant surface gravities measured at the 1 bar pressure level).
