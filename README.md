# EazzBills Seed Assets

Static 400x400 JPEG images for all categories, category-scoped subcategories, and products seeded by `backend/app/database/master_seeding.py`.

## Structure
- `images/categories/<category>.jpg` (26 categories)
- `images/subcategories/<category>--<subcategory>.jpg` (105 category-scoped subcategories)
- `images/products/<category>--<subcategory>-1.jpg` & `-2.jpg` (198 distinct standard products)
- `images/products/<special-product>.jpg` (6 special products)
- `manifest.json` — exact lookup mapping
- `CREDITS.md` — source & license record for every asset
