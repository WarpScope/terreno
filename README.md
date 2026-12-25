# Terreno: the whole Moon in height and colour tiles

Open terrain tiles of the Moon, made from measurements of NASA's Lunar Reconnaissance Orbiter (LRO). Any map, globe, game or classroom project can use them. [WarpScope](https://warpscope.github.io/) is the first project that reads them.

**Em português:** ladrilhos abertos com o relevo e a cor da Lua inteira, feitos de medidas da sonda LRO, da NASA. Qualquer projeto pode usar, com crédito.

- **Download (213 MB):** [release `lua-v2`](https://github.com/WarpScope/terreno/releases/tag/lua-v2)
- **Project page:** <https://warpscope.github.io/terreno/>

## Get the data

Download the release package and serve your own copy. The project page shows the same files and is where WarpScope reads them, but it is not a public tile server: GitHub Pages has a soft limit of 100 GB per month.

## Format of `lua/v2`

- `altura/{level}/{row}/{column}.webp`: height, levels 0 to 3 (8, 16, 32 and 64 pixels per degree).
- `cor/{level}/{row}/{column}.webp`: brightness and tint, sRGB, levels 0 to 2.
- Equirectangular grid. A level 0 tile covers 45°; each level halves that. Row 0 starts at 90° N and column 0 at 180° W.
- Lossless WebP, 362 × 362 pixels: 360 of the tile plus a 1-pixel border from its neighbours.
- Height in metres above the 1737.4 km sphere: `(R × 256 + G) × B × 0.5 − 10000`. `B` is constant inside a tile. Read the exact bytes: turn off colour management and alpha premultiplication.
- `indice.json` holds the grid, the format and the sources. `lua/v2.sha256` lists the sha256 of every file.

A published folder is never rewritten. New data gets a new folder.

## Sources and what was changed

| Source | Used for |
|---|---|
| [`ldem_64_uint.tif`](https://assets.science.nasa.gov/content/dam/science/cds/svs/a000000/a004700/a004720/ldem_64_uint.tif), CGI Moon Kit, from the LOLA laser altimeter | height |
| [`lroc_color_poles_8k.tif`](https://assets.science.nasa.gov/content/dam/science/cds/svs/a000000/a004700/a004720/lroc_color_poles_8k.tif), CGI Moon Kit, from the LROC WAC Hapke-normalized mosaic | brightness from 50° S to 50° N |
| [`ldam_10_float.img`](https://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/FLOAT_IMG/LDAM_10_FLOAT.IMG), LOLA, PDS data set LRO-L-LOLA-4-GDR-V1.0 | brightness beyond 58°, blended from 50° |

- **Height:** north–south laser-track stripes were reduced (4 to 14 m RMS). Coarser levels are averages. Heights are rounded to a step chosen per tile: 0.5 to 5 m at level 3, up to 8 m at level 2 and up to 16 m at levels 0 and 1. No relief was added.
- **Colour:** one brightness channel with a single average lunar tint, not a per-pixel colour measurement. Polar laser brightness was smoothed over 4 km and scaled to match the camera mosaic.

Made for display and education. For science, use the original data. Don't use it for navigation.

## Credit and license

Source credit: NASA's Scientific Visualization Studio ([CGI Moon Kit](https://svs.gsfc.nasa.gov/4720), Ernie Wright and Noah Petro). LRO data: LOLA (NASA/GSFC, MIT) and LROC WAC (NASA/GSFC/Arizona State University).

NASA states that its content is [generally not subject to copyright in the United States](https://www.nasa.gov/nasa-brand-center/images-and-media/), and the LROC team states that its products in NASA's Planetary Data System are [in the public domain](https://lroc.im-ldi.com/about/terms). This project claims no rights over that material. NASA has not reviewed or endorsed it.

WarpScope's own contribution (processing, documentation and scripts) is under [CC BY 4.0](LICENSE). Suggested credit: "Moon tiles: WarpScope (CC BY 4.0), from NASA LRO data (LOLA, LROC)".

## Rebuild the site

`pacotes.txt` lists each package with its sha256. `bash monta.sh <new folder>` downloads, checks and unpacks them. The workflow "Publish the data" does the same and publishes; it only runs by hand.
