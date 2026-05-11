# Data Issues / Questions Before Coding

This file has been updated after user confirmation. The previous Fargo blockers are now mostly resolved.

## Confirmed corrections / assumptions

1. **Ruben and Verona market label**
   - Source text says `DDP Tibro`, but this is a label error only.
   - It does not affect pricing.

2. **Korgen filler extra currency**
   - Treat Korgen filler extra shown as `+£100` as **€100**.

3. **Boston / Denver steel finish grouping**
   - Anthracite and industrial steel intentionally have the same price.
   - The UI can show them as separate choices mapped to the same price row.

4. **V1 product scope**
   - Focus on dining table tops / dining tables and extension leaves.
   - Do not focus on coffee tables or benches in V1.
   - Use `data/prices_table_focus.json` for the app where possible. Keep `data/prices_flat.json` for audit/source completeness.

## Fargo confirmed rules

### Fargo filler pricing

Included / no price impact:
- Open knots & cracks
- Light brown filler
- Dark brown filler
- Black filler

Extra charge:
- Metal filler: +€105 per full table top; +€32 per extension leaf
- Crystal filler: +€105 per full table top; +€32 per extension leaf

Example calculation:
- Fargo 140×90 oiled oak table top: €494
- Two 50×90 extension leaves: €213 + €213
- Metal filler: €105 for main top + €32 + €32 for the two leaves
- Total before legs/finish surcharge: €494 + €213 + €213 + €105 + €32 + €32 = €1,089

### Fargo extension compatibility

- A Fargo dining table can have one extension leaf or two extension leaves.
- Extension leaf width must match the table width.
- Extension widths are available for 90, 100, 110 and 120 cm table widths.
- `50×120` is unavailable.
- Tables shorter than 200 cm can use 50 cm extension leaves only.
- Tables 200 cm and longer can use 50 cm or 60 cm extension leaves where the source data has the matching width.

### Fargo legs

- All Fargo dining-table legs are available for every Fargo dining-table size.
- Wood and metal legs are available for every Fargo dining-table size.
- There are no restrictions for 260 cm or 280 cm tables.
- Restrictions only begin for very long tables over 280 cm.
- Very long Fargo 300 cm+ tables are in a separate source tab and should be included in the configurator as a separate long-table category.

### Fargo edges

- All Fargo edge options are available on all Fargo table sizes.
- All Fargo edge options are available with extension leaves.
- Grain-direction notes can be displayed as informational text; they are not pricing blockers.

### Fargo Express

- Fargo Express is separate from standard Fargo.
- Express has the most popular options already paired with specific leg options.
- Users cannot choose different standard Fargo legs in Fargo Express.
- Express has faster lead time and better price because the offer is standardised.
- Use only the source-listed Fargo Express combinations.

### Fargo materials and finish surcharges

- Ash prices are available in `FARGO DT & CT  ASH- table tops`.
- Walnut prices are separate table-top rows in `FARGO DT & CT - table tops`, source cells E17:E33.
- Clear lacquer surcharge applies to Fargo: +10%.
- Black matt stained & lacquered oak surcharge applies to Fargo: +15%.
- These finish surcharges apply to the table top only, not legs.

## Remaining things to handle carefully

1. **Source row rounding**
   - Source formulas create decimal prices. For agent UI, show nearest EUR unless management wants cents displayed.

2. **Very long table UX**
   - Fargo 300 cm+ and Nature Art 300 cm+ are included in the cleaned data. UI should separate them visually as “Very long tables” so agents understand they are a different category.

3. **Images are not included**
   - Add 1–3 static images per range later. V1 images do not need to change by option.

4. **Do not infer unavailable options**
   - Especially for Fargo Express and long-table categories, use only listed source combinations.
