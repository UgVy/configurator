# Claude Prompt: Build Plan First for BeNeLux Table Pricelist Configurator

You are helping build an internal wholesale table price configurator for Qualita / Fornestas agents.

Important first step: before planning or coding, list the exact files and folders you can see in the project, especially `data/`, `Assets/`, and `Brochures/`. If you cannot access a file or folder mentioned below, say so clearly and continue with the available files only.

Before coding, inspect the provided data folder and produce a build plan, data validation strategy, and then implement a simple V1 static HTML configurator.

Competitor UX reference:
https://3d.kristensen.com/

Use the competitor only as inspiration for:
- step-by-step configuration
- clear option grouping
- static visual confirmation
- configuration summary
- final price output

Do not copy their branding, assets, 3D design, or exact interface.

## Project goal

Build Version 1 of a BeNeLux wholesale **dining table / table-top** price configurator for internal agents.

Agents should be able to:
1. Choose a range: Ruben, Verona, Altea, Fargo, Fargo Express, Nature Art, Boston, Denver, Korgen, Nashville, Spider.
2. Choose the available table type/size/material/finish/edge/filler/gap type/leg/extension where relevant.
3. Get a final wholesale price in EUR excluding VAT.
4. See a clear configuration summary that can be copied into an email or quote.

## V1 scope

Include:
- Static HTML/CSS/JS app.
- Local JSON data loading. Prefer `data/prices_table_focus.json` for V1. Use `data/prices_flat.json` only for audit or if a required row is missing.
- Static image/gallery per selected range.
- Optional thumbnails for finishes, fillers, edges and gap types where images are available.
- No login.
- No database.
- No 3D rendering.
- No online checkout.
- No dynamic image-by-every-option logic.
- Final price in EUR excluding VAT.
- Delivery note/rule for orders below EUR 1,000 where applicable.

Exclude from V1:
- Coffee tables.
- Benches.
- Cabinet furniture.
- Chairs.
- Individual isolated leg images, because these are not available yet.

## Data files

Use these files:
- `data/prices_table_focus.json` — recommended app data source.
- `data/prices_flat.json` — full extraction/audit source if available.
- `data/fargo_rules.json` — confirmed Fargo rules.
- `data/confirmed_corrections.json` — user-confirmed corrections.
- `DATA_ISSUES.md` — remaining cautions.
- `ASSET_GUIDE.md` — visual asset structure and rules.
- `README.md` if available.

If any referenced file is missing, proceed with the available files and clearly state what is missing.

## Visual assets

The project includes an `Assets` folder with this structure:

```text
Assets/
  Edges/
  Fillers (Nature Art excluded)/
  Finishes/
  Gap Types/
  Nature Art Fillers/
  ranges/
```

There is also a `Brochures/` folder in the Pricelist configurator project for reference.

### Assets/ranges/

The `ranges` folder contains folders for individual ranges, for example Fargo, Fargo Express, Nature Art, Boston, Denver, Korgen, Nashville, Ruben, Verona, Altea and Spider. Each range folder contains 1–3 lifestyle/product photos.

Use these images as the main visual representation after the agent selects a range. For V1, show one static hero image or a small gallery. These images do not need to change when options are selected.

### Assets/Edges/

Contains edge images. Use these beside edge choices where possible.

Important: not every table has every edge. Only show edge choices valid for the selected range/product according to data/rules.

### Assets/Gap Types/

Contains images for Fargo and Nature Art table-top/gap styles. This corresponds to the “Table Tops” visual section in the brochure.

Use these only where the selected range includes a table-top/gap type choice.

### Assets/Finishes/

Contains finish images. Most finishes are shared between ranges. Use these thumbnails where filenames can be matched safely. If no image matches, show the text option only.

### Assets/Fillers (Nature Art excluded)/

Contains shared filler images for most ranges, excluding Nature Art.

Use these for Fargo and other non-Nature-Art ranges.

### Assets/Nature Art Fillers/

Contains Nature Art-specific epoxy/filler visuals. Nature Art uses different epoxy-style fillers, so do not use the general filler folder for Nature Art.

### Missing leg images

There are no separate isolated photos of every leg option.

For V1:
- Do not require individual leg images.
- Display leg options as text labels/codes.
- If range lifestyle photos show different legs, use them as static examples only.
- Do not generate fake leg images.
- Do not block configuration if leg images are missing.

### Image robustness

The app must not break when an image is missing. Show a neutral placeholder and continue.

Use case-insensitive matching where helpful because folder names may contain spaces and different capitalization.

## Brochures folder

Use the `Brochures/` folder only as product/visual reference. Do not treat brochure text as the primary pricing source. Pricing should come from the cleaned data files.

## Critical pricing logic

### Fargo standard range

Fargo is modular.

Calculate:
`final_price = table_top_price + dining_table_leg_price + selected_extension_leaf_prices + selected_filler_extras + finish_surcharge_on_table_top_only + delivery_charge_if_applicable`

Use only dining-table/table-top rows and dining-table leg rows. Do not focus on benches or coffee tables.

Filler rules:
- Open knots & cracks: no price impact.
- Light brown filler: no price impact.
- Dark brown filler: no price impact.
- Black filler: no price impact.
- Metal filler: +€105 per full table top and +€32 per extension leaf.
- Crystal filler: +€105 per full table top and +€32 per extension leaf.

Extension rules:
- Agent can choose one extension leaf or two extension leaves.
- Extension leaf width must match table width.
- Available widths: 90, 100, 110, 120 cm.
- 50×120 is unavailable.
- Tables shorter than 200 cm can use 50 cm leaves only.
- Tables 200 cm and longer can use 50 cm or 60 cm leaves where listed.

Leg rules:
- All Fargo dining-table legs are available for every Fargo dining-table size.
- Wood and metal legs are available for every Fargo dining-table size.
- No restrictions up to 280 cm.
- Very long Fargo 300 cm+ tables are in a separate source tab and should be included as a separate “Very long table” category.

Edge rules:
- All Fargo edge options are available on all Fargo table sizes.
- All Fargo edge options are available with extension leaves.

Finish/material rules:
- Ash is available in the Fargo ASH table-top source rows.
- Walnut is priced as separate Fargo table-top rows.
- Clear lacquer: +10% surcharge, applied to table top only.
- Black matt stained & lacquered oak: +15% surcharge, applied to table top only.
- Do not apply these surcharges to legs.

Example Fargo calculation:
Fargo 140×90 oiled oak top + two 50×90 extension leaves + metal filler:
`494 + 213 + 213 + 105 + 32 + 32 = 1089` before leg price and any finish surcharge.

### Fargo Express

Fargo Express is not standard Fargo.
It is a simplified offer with popular options pre-paired with leg options.
Do not let agents select different standard Fargo legs for Express.
Use only complete-product combinations listed in the Fargo Express rows.
Fargo Express has faster lead time and better pricing because options are standardized.

### Nature Art

Nature Art is complete-product matrix pricing by size and leg code.
Include the `NATURE ART 300+cm` rows as a separate “Very long table” category.
Apply finish surcharge only where allowed by source/rules.
Use Nature Art-specific filler visuals from `Assets/Nature Art Fillers/`.

### Boston / Denver

Boston and Denver are complete-product matrix pricing by size/material/steel finish/extension configuration.
Anthracite and industrial steel intentionally have the same price. The UI may show them separately but map them to the same underlying price row.

### Korgen

Treat filler extra shown as `+£100` in source as **€100**.

### Ruben / Verona

If the source says `DDP Tibro`, treat this as a label error only. It does not affect pricing.

## Required UI behavior

1. Each dropdown should update the next dropdown based on valid available combinations.
2. Invalid combinations should not be selectable.
3. Display source-sheet reference for debugging in small text.
4. Display price breakdown:
   - base/table-top price
   - leg price if modular
   - extension leaves
   - filler extras
   - finish surcharge
   - delivery charge if applicable
   - final price
5. Include a “copy configuration” button.
6. Include a “reset” button.
7. Include a “data warning” section if the chosen range has known caveats from DATA_ISSUES.md.
8. Display rounded EUR prices for agents unless the user explicitly wants decimals.
9. Show range images from `Assets/ranges/` where available.
10. Show edge/filler/finish/gap thumbnails where available, but never let missing images block pricing.

## Recommended implementation

Create:
- `index.html`
- `styles.css`
- `app.js`

Use vanilla JavaScript unless you strongly justify another choice.

## Work order

1. Inspect the data files and visible folder structure.
2. List the exact files/folders you can access.
3. Summarize the data model.
4. Identify any blockers or assumptions.
5. Build the static app.
6. Add simple test cases in comments or a `tests.md` file.
7. Make sure Fargo modular calculation works separately from matrix ranges.
8. Make sure Fargo Express does not use standard Fargo legs.
9. Make sure visuals are optional and robust.

## Quality bar

The app should be clean, practical and agent-friendly, not decorative. Prioritize pricing accuracy, speed, and clear option flow over visual complexity.
