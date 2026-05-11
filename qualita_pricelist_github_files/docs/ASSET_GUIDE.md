# Visual Asset Guide for Claude Configurator

## Actual project asset structure

The user has added a separate `Assets` folder in the Pricelist configurator project. Claude should use this structure and should not invent a new one unless it creates a compatibility mapping.

Expected top-level visual folders:

```text
Assets/
  Edges/
  Fillers (Nature Art excluded)/
  Finishes/
  Gap Types/
  Nature Art Fillers/
  ranges/
```

The broader project folder also includes:

```text
Brochures/
```

Use the `Brochures` folder as visual/product reference only. Do not scrape pricing from brochures unless specifically instructed; pricing source is the cleaned JSON/CSV data.

## How to use each folder

### Assets/ranges/

Contains range folders such as:
- FARGO
- FARGO Express
- Nature Art
- Boston
- Denver
- Korgen
- Nashville
- Ruben
- Verona
- Altea
- Spider

Each range folder contains 1–3 lifestyle/product photos.

Use these photos as the main visual representation when the agent chooses a range. For V1, one static hero image per selected range is enough. If there are multiple images, show them as a small gallery or thumbnails. The image does not need to change dynamically when options change.

### Assets/Edges/

Contains edge profile images. Use these images beside or inside the edge selection UI.

Important: not every table range necessarily has every edge. The UI must only show edge options that are valid for the selected range/product according to the cleaned data and rules.

### Assets/Gap Types/

Contains images for the table-top/gap styles used mainly for Fargo and Nature Art. This corresponds to the “Table Tops” / gap type visual section in the brochure, for example standard, diagonal gap, vertical gap or similar top-construction/gap choices.

Use these images when the selected range includes a gap/table-top construction choice. Do not force this option for ranges where it is not relevant.

### Assets/Finishes/

Contains shared finish images. Most finishes are shared across ranges.

Use these as thumbnails for finish options where filenames can be matched safely. If a finish image cannot be matched, show the text option only.

### Assets/Fillers (Nature Art excluded)/

Contains regular/shared filler images excluding Nature Art.

Use these for ranges such as Fargo, Korgen, Boston, Denver, etc., where the standard filler options apply.

Confirmed Fargo filler logic:
- Open knots & cracks: no price impact.
- Light brown filler: no price impact.
- Dark brown filler: no price impact.
- Black filler: no price impact.
- Metal filler: extra charge.
- Crystal filler: extra charge.

### Assets/Nature Art Fillers/

Contains Nature Art-specific epoxy/filler visuals.

Nature Art should not reuse the regular filler folder because Nature Art has a different product concept and epoxy style.

Use Nature Art filler images only when Nature Art is selected.

## Missing leg visuals

There are no separate isolated photos of every leg option.

For V1:
- Do not require individual leg photos.
- Display leg options as text labels/codes.
- If full-table photos show different leg styles, use them only as static range examples.
- Do not block the configurator if a leg image is missing.
- Do not generate fake leg images.

## Asset loading requirements

The app should be robust:
- If an image path fails, show a neutral placeholder.
- Do not break the configurator because of missing images.
- Prefer pricing accuracy over visual completeness.
- Use case-insensitive matching where possible because folder names may include spaces/capitalization.
- Create a small asset map in JavaScript if needed, instead of relying only on automatic filename matching.

## V1 visual priority

1. Range hero/lifestyle photos.
2. Edge thumbnails.
3. Finish thumbnails.
4. Filler thumbnails.
5. Gap/table-top construction images.
6. Leg visuals are optional and should remain text-only for now.
