# Drake Iceman Release - Landing Page

## Setup

1. Place the album cover image in this folder named `album-cover.jpg`
2. Open `index.html` in a browser

## Design Details

- Single landing page with no functional buttons
- Title: "ICEMAN" in large icy gradient text with glow animation
- Album cover displayed with animated glowing border
- Release date: **May 15 at 12:00 AM**
- Edgy/icy theme with:
  - Dark background (#0a0a0f)
  - Floating ice shard decorations
  - Crack line SVG overlays
  - Falling snowflake particles (60 animated flakes)
  - Blue/cyan color palette (gradients from white to deep blue)
  - Pulsing glow effects on title and album frame
  - Frost noise texture overlay

## Image

The page expects an image file called `album-cover.jpg` in the same folder. Replace this with Drake's Iceman album cover art.

## Fonts

Uses Google Fonts (requires internet):
- **Orbitron** - for the title and date (futuristic/edgy)
- **Inter** - base font

## Customization

- To change the title text, edit the `<h1>` tag and the `content: 'ICEMAN'` in `.title::after`
- To change the date/time, edit the `.release-date` and `.release-time` divs
- To adjust snowfall intensity, change `flakeCount` in the script (currently 60)
- To change the glow color, modify the `#4fc3f7` and `#0288d1` values throughout the CSS
