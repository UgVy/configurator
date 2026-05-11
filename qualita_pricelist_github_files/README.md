# Qualita / Fornestas BeNeLux Pricelist Configurator Files

This repository package is prepared for Lovable/GitHub use.

## Included

- `public/data/` — cleaned price/configurator JSON and CSV files.
- `public/assets/` — web-safe folder structure for range photos, finishes, fillers, edges and gap types.
- `public/assets/asset-manifest.json` — source-of-truth map for image paths.
- `docs/` — prompts and notes for Lovable/Claude.

## Add your real images here

```text
public/assets/ranges/fargo/hero.jpg
public/assets/ranges/fargo/01.jpg
public/assets/ranges/nature-art/hero.jpg
public/assets/finishes/oak-oiled.jpg
public/assets/fillers/black-filler.jpg
public/assets/edges/f02-straight-edge.jpg
public/assets/gap-types/standard.jpg
```

Use lowercase web-safe filenames. Avoid spaces, brackets and special characters.

## App fetch paths

The app should fetch:

```text
/data/prices_table_focus.json
/data/fargo_rules.json
/data/confirmed_corrections.json
/assets/asset-manifest.json
```

Final image URLs should be root-relative, for example `/assets/ranges/fargo/hero.jpg`.

## Recommended workflow

1. Create a new GitHub repository.
2. Upload the contents of this package to the repository root.
3. Add/replace real images in `public/assets/`.
4. Update `public/assets/asset-manifest.json` if filenames differ.
5. Connect the repository to Lovable.
6. Paste the prompt from `docs/LOVABLE_GITHUB_PROMPT.md` into Lovable.
