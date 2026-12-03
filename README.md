# EazzBills Seed Images

This archive contains 400x400 JPEG images for all categories, subcategories, and special products seeded by `backend/app/database/master_seeding.py`.

## Structure
- `images/categories/<slug>.jpg` (26 categories)
- `images/subcategories/<slug>.jpg` (85 unique subcategories)
- `images/products/<slug>.jpg` (6 special products)
- `manifest.json` (exact mapping from `master_seeding.py` names to image paths)

## Hosting on GitHub Pages
1. Create a public GitHub repository (e.g. `eazzbills-assets`).
2. Extract this zip into the repository root and push to `main`.
3. Enable GitHub Pages (Settings -> Pages -> Deploy from `main` branch `/ (root)`).
4. Share the base URL (e.g. `https://<username>.github.io/eazzbills-assets/`) to update `get_image_url()` in `master_seeding.py`.
