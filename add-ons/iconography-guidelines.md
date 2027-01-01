---
description: SVG and iconography guidelines for Thunderbird add-ons.
---

# SVG and Iconography Guidelines for Add-ons

Follow these guidelines to create icons that match Thunderbird's design language.

## SVG for Toolbar Buttons

### Size

Toolbar button SVGs should be 16x16 pixels.

### Color

Use the following color for toolbar icons:

```css
fill: currentColor;
```

This ensures the icon adapts to the Thunderbird theme's color scheme.

### Example SVG

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 16 16">
  <path d="M3 3h10v10H3z" fill="currentColor"/>
</svg>
```

## HiDPI PNGs

For PNG icons, provide variants for different pixel densities:

| File | Size | Use Case |
|---|---|---|
| `icon.png` | 16x16 | Standard DPI |
| `icon@2x.png` | 32x32 | HiDPI displays |
| `icon-48.png` | 48x48 | Large toolbar icons |
| `icon-64.png` | 64x64 | Add-on management page |

### manifest.json Configuration

```json
{
  "icons": {
    "16": "icons/icon.png",
    "32": "icons/icon@2x.png",
    "48": "icons/icon-48.png",
    "64": "icons/icon-64.png",
    "128": "icons/icon-128.png"
  }
}
```

## Recommended Software

| Tool | Platform | Purpose |
|---|---|---|
| [Inkscape](https://inkscape.org/) | All | SVG creation/editing |
| [Figma](https://www.figma.com/) | Web, Desktop | UI design and prototyping |
| [GIMP](https://www.gimp.org/) | All | Raster image editing |
| [Squoosh](https://squoosh.app/) | Web | Image optimization |

## Best Practices

- Keep icons simple and recognizable at small sizes
- Use consistent stroke widths (1-2px recommended)
- Avoid thin lines that disappear at 16x16
- Test icons in both light and dark themes
- Ensure sufficient contrast with the background
- Use standard icon sizes (16, 32, 48, 64, 128)
- Provide both SVG (preferred) and PNG versions
