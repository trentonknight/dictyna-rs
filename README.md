# dictyna-rs

A headless, high-precision **GeoRust** map engine built for rendering protractor-calibrated 1:24,000 scale land navigation and public land hunting maps with Military Grid Reference System (MGRS) and U.S. National Grid (USNG) overlays.

Named after **Diktynna** (Δίκτυννα), the ancient Cretan nymph of mountain hunting and wilderness, `dictyna-rs` compiles vector PDFs, raster basemaps, metric grid lines, margin coordinate ticks, and cartographic collars directly into print-ready files without requiring desktop GIS software or GUI overhead.

---

## License & Commercial Terms

`dictyna-rs` is released under the **GNU Affero General Public License v3.0 (AGPLv3)** with commercial licensing options:

1. **Open Source (AGPLv3)**: Free for individuals, land navigators, and open-source contributors. Anyone hosting `dictyna-rs` as a network service or building upon it must share their source code under AGPLv3.
2. **Commercial Licensing & Paid Support**: For commercial platforms, closed-source SaaS integrations, custom cartographic layout development, enterprise SLAs, or dedicated technical support, dual-licensing contracts are available.

---

## Core Features

* **Sub-Millisecond Engine**: Built in pure Rust using established `georust` crates (`geo`, `proj`, `mgrs`, `geozero`, `printpdf`).
* **Protractor-Calibrated Accuracy**: Guarantees exact 1:24,000 scale geometry on 11×17 inch Tabloid paper (1 cm on paper = 240 m on ground), matching standard GTA 5-2-12 physical protractors.
* **Declarative Configuration**: Driven entirely by TOML config files (`map_config.toml`). Change projections, spatial extents, raster basemaps, vector layers, margin ticks, and collar sidebars without recompiling code.
* **Multi-Agency Asset Support**: Seamlessly ingests USGS Topo basemaps, FEMA/FGDC USNG grid layers, NCWRC Game Lands, Maine Wildlife Management Districts (WMDs), and local GeoPackage/GeoJSON vector layers.
* **Vector Graphics Output**: Renders razor-sharp 300+ DPI PDF files with embedded typography, metric margin labels, magnetic declination diagrams, and customizable sidebar panels.

---

## Cargo.toml

```toml
[package]
name = "dictyna"
version = "0.1.0"
edition = "2021"
authors = ["Dictyna Maintainers"]
description = "Headless GeoRust engine for rendering 1:24,000 scale MGRS/USNG public land hunting maps."
readme = "README.md"
license = "AGPL-3.0-or-later"
keywords = ["gis", "georust", "mgrs", "hunting", "pdf"]
categories = ["command-line-utilities", "science::geo"]

[dependencies]
geo = "0.28"
geo-types = "0.7"
proj = "0.27"
mgrs = "0.1"
geozero = "0.11"
printpdf = "0.7"
serde = { version = "1.0", features = ["derive"] }
toml = "0.8"
reqwest = { version = "0.11", features = ["blocking"] }
image = "0.24"
```

---

## Quick Start

### 1. Build from Source

```bash
cargo build --release
```

### 2. Run Map Compilation

```bash
./target/release/dictyna --config map_config.toml --output sector_4_map.pdf
```

---

## Architecture & Schema Reference

For complete pipeline specifications, spatial extent math, and TOML layout blueprints, refer to the accompanying architecture specification document (`georust-map-engine-architecture-v2.md`).
