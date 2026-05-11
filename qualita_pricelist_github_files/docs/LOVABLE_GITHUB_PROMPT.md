Build a clean internal wholesale dining table price configurator website for Qualita / Fornestas agents.

Use the files already in this GitHub repository.

## First step

Before coding, list the exact files and folders you can see under:

- `/public/data/`
- `/public/assets/`
- `/public/assets/ranges/`

If any referenced file is missing, say so clearly and continue with available files.

## Data sources

Use:

- `/data/prices_table_focus.json`
- `/data/fargo_rules.json`
- `/data/confirmed_corrections.json`
- `/assets/asset-manifest.json`

Use `asset-manifest.json` as the source of truth for all visuals. Do not guess image paths. If an image is missing, show a neutral placeholder and keep the configurator working.

## Website goal

Create an internal BeNeLux wholesale dining table / table-top price configurator for agents.

Agents should be able to:

1. Choose a range: Ruben, Verona, Altea, Fargo, Fargo Express, Nature Art, Boston, Denver, Korgen, Nashville, Spider.
2. See 1–3 table photos of the chosen range from `/assets/ranges/{range-id}/`.
3. Choose valid configuration options.
4. Get a live wholesale EUR price excluding VAT.
5. Copy a quote-style configuration summary.

## Visual behavior

- Show a large hero image for the selected range.
- Show thumbnails if multiple range images exist.
- Use finish/filler/edge/gap thumbnails where mapped in `asset-manifest.json`.
- Do not require separate leg images; they do not exist.
- Show leg options as text labels/codes.
- Range photos are static examples and do not need to update for every selected option.

## Scope

Include:

- dining tables / table tops
- extension leaves where relevant
- static visuals
- price breakdown
- copy configuration button
- reset button

Exclude:

- coffee tables
- benches
- cabinets
- chairs
- checkout
- login
- 3D rendering

## Pricing logic

### Fargo standard

Fargo is modular:

`final_price = table_top_price + dining_table_leg_price + selected_extension_leaf_prices + selected_filler_extras + finish_surcharge_on_table_top_only + delivery_charge_if_applicable`

Filler rules:

- Open knots & cracks: no price impact
- Light brown filler: no price impact
- Dark brown filler: no price impact
- Black filler: no price impact
- Metal filler: +€105 per full table top and +€32 per extension leaf
- Crystal filler: +€105 per full table top and +€32 per extension leaf

Extension rules:

- 0, 1 or 2 extension leaves
- extension leaf width must match table width
- widths: 90, 100, 110, 120 cm
- 50×120 is unavailable
- tables shorter than 200 cm: 50 cm leaves only
- tables 200 cm and longer: 50 cm or 60 cm leaves where listed

Leg rules:

- all Fargo dining-table legs are available for every Fargo dining-table size
- no restrictions up to 280 cm
- very long 300 cm+ Fargo rows should be shown as a separate “Very long table” category if data exists

Finish rules:

- clear lacquer +10%, table top only
- black matt stained & lacquered oak +15%, table top only
- do not apply these surcharges to legs

Example Fargo check:
Fargo 140×90 oiled oak top + two 50×90 extension leaves + metal filler:
`494 + 213 + 213 + 105 + 32 + 32 = 1089` before leg price and any finish surcharge.

### Fargo Express

Fargo Express is not standard Fargo. It is a simplified complete-product offer with popular options already paired with legs. Do not allow standard Fargo legs to be selected for Fargo Express.

### Nature Art

Nature Art is complete-product matrix pricing by size and leg code. Use Nature Art-specific filler visuals from `/assets/nature-art-fillers/`.

### Boston / Denver

Matrix-priced ranges. Anthracite and industrial steel intentionally share the same price, but can be shown as separate choices.

### Korgen

Treat filler extra shown as `+£100` in source as €100.

### Ruben / Verona

If source data says `DDP Tibro`, treat this as a label error only. It does not affect pricing.

## UI

Use a clean two-column layout:

Left:
- range selector
- option selectors

Right:
- selected range image gallery
- price breakdown
- configuration summary
- copy/reset buttons

Prioritize accuracy and clarity over decoration.
