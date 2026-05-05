# 🧱 LEGO Mosaic Color Data (2026)

**Open-source color palette, part reference, and size/cost data for LEGO-compatible 1×1 mosaic projects.**

This dataset is maintained by [BMBrick](https://www.bmbrick.com) and verified against official LEGO Pick a Brick, Webrick (GoBricks), and BrickLink catalogs as of April 2026.

---

## 📊 What's Inside

| File | Format | Description |
|------|--------|-------------|
| [`data/colors.json`](data/colors.json) | JSON | 114 verified colors with hex values, surface types, BrickLink IDs, and route availability |
| [`data/colors.csv`](data/colors.csv) | CSV | Same data in spreadsheet-friendly format |
| [`data/route-palettes.json`](data/route-palettes.json) | JSON | Color palettes grouped by sourcing route and part type |
| [`data/palette-summary.json`](data/palette-summary.json) | JSON | Palette counts per route × part combination |
| [`data/size-chart.json`](data/size-chart.json) | JSON | Common mosaic sizes with piece counts, cost estimates, and build times |
| [`data/parts.json`](data/parts.json) | JSON | Part specifications for 3024 (square) and 98138 (round) tiles |

---

## 🎨 Palette Overview

| Route | Part | Total Colors | Solid | Transparent | Metallic |
|-------|------|:------------:|:-----:|:-----------:|:--------:|
| LEGO Pick a Brick | 3024 (Square) | 42 | 39 | 0 | 1 |
| LEGO Pick a Brick | 98138 (Round) | 54 | 41 | 12 | 2 |
| Webrick | 3024 (Square) | 60 | 40 | 11 | 3 |
| Webrick | 98138 (Round) | 56 | 37 | 11 | 3 |

---

## 📐 Size & Cost Reference

| Size | Pieces | Baseplates | LEGO PAB Cost | Webrick Cost | Difficulty |
|------|:------:|:----------:|:-------------:|:------------:|:----------:|
| 48×48 | 2,304 | 9 | ~$138 | ~$69 | Beginner |
| 48×64 | 3,072 | 12 | ~$184 | ~$92 | Intermediate |
| 64×64 | 4,096 | 16 | ~$246 | ~$123 | Intermediate |
| 96×64 | 6,144 | 24 | ~$369 | ~$184 | Advanced |
| 96×96 | 9,216 | 36 | ~$553 | ~$277 | Advanced |

> **Note**: LEGO PAB costs assume ~$0.06/piece for 3024 plates. Webrick costs assume ~$0.03/piece. Actual prices vary by color and availability. Structure parts (baseplates, connectors) are not included.

---

## 🔧 Parts Reference

### Mosaic Tiles

| Part ID | Name | Shape | Best For |
|---------|------|-------|----------|
| **3024** | Plate 1×1 | Square | Portraits, detailed photos, text designs |
| **98138** | Tile Round 1×1 | Round | Pop-art, abstract, landscapes |

### Structure

| Part ID | Name | Use |
|---------|------|-----|
| **65803** | Technic Plate 16×16 | Baseplate (pro standard for large mosaics) |
| **2780** | Technic Pin with Friction | Connects baseplates together |

---

## 💡 Usage Examples

### JavaScript / Node.js

```javascript
import colors from './data/colors.json' assert { type: 'json' };

// Find all colors available on LEGO PAB for square plates
const legoPalette = colors.filter(c => c.available_in.lego_3024);
console.log(`LEGO 3024 palette: ${legoPalette.length} colors`);

// Get all warm-tone reds
const reds = colors.filter(c => {
  const r = parseInt(c.hex.slice(1, 3), 16);
  const g = parseInt(c.hex.slice(3, 5), 16);
  return r > 180 && g < 100;
});
console.log('Red-family colors:', reds.map(c => c.name));
```

### Python

```python
import json

with open('data/colors.json') as f:
    colors = json.load(f)

# Cross-reference with BrickLink
for c in colors:
    if c['bricklink_color_id']:
        print(f"{c['name']} → BrickLink ID: {c['bricklink_color_id']}, Hex: {c['hex']}")
```

---

## 📝 Data Schema

### colors.json

```jsonc
{
  "color_id": "solid:1E5AA8",     // Canonical ID (surface:hex)
  "hex": "#1E5AA8",               // Display hex value
  "name": "Blue",                 // Common display name
  "surface": "solid",             // solid | transparent | metallic | milky | unique
  "bricklink_name": "Blue",       // BrickLink catalog name
  "bricklink_color_id": 7,        // BrickLink color ID (for XML exports)
  "lego_color_code": "23",        // LEGO internal color code
  "tier": 1,                      // 1=common, 2=uncommon, 3=rare
  "available_in": {
    "lego_3024": true,            // Available on LEGO PAB as square plate
    "lego_98138": true,           // Available on LEGO PAB as round tile
    "webrick_3024": true,         // Available on Webrick as square plate
    "webrick_98138": true         // Available on Webrick as round tile
  }
}
```

---

## ⚠️ Disclaimer

- **LEGO®** is a trademark of the LEGO Group, which does not sponsor, authorize, or endorse this dataset.
- **BrickLink®** is a trademark of BrickLink (an affiliate of the LEGO Group).
- **Webrick / GoBricks** is a third-party compatible brick manufacturer.
- Prices are estimates based on publicly listed catalog data and may change without notice.
- This dataset is provided as-is for educational and planning purposes.

---

## 🔄 Updates

This dataset is updated periodically as vendor catalogs change. Last verified: **April 2026**.

To report inaccuracies or request updates, please [open an issue](../../issues).

---

## 📄 License

[MIT](LICENSE) — Free to use in any project, commercial or personal.

---

<p align="center">
  <sub>Maintained by <a href="https://www.bmbrick.com">BMBrick</a> — Browser-based LEGO mosaic planning tool</sub>
</p>
