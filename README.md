# Liftable food database

This repo publishes `foods.sqlite`, the food database inside the Liftable iPhone app. The app searches it offline when you log food. Each release has one database file, tagged by its build date, such as `fooddb-2026-11-30`. Download it from [Releases](https://github.com/pedrosousa13/liftable-food-db/releases).

The database holds only data from the public sources below. It holds no user data.

## Sources

- **USDA FoodData Central**: Foundation Foods (CSV release 2026-04-30) and SR Legacy (CSV release 2018-04). Data from USDA FoodData Central, https://fdc.nal.usda.gov.
- **Ciqual 2025**: Anses. 2025. Table de composition nutritionnelle des aliments Ciqual, https://ciqual.anses.fr.
- **Open Food Facts**: a subset of the export of 2026-11-30, with the most scanned products sold in Europe that have energy, protein, carbohydrates and fat per 100 g or 100 ml. Data from Open Food Facts, https://openfoodfacts.org.

USDA, Anses and Open Food Facts don't endorse Liftable.

## Licence

This database is made available under the [Open Database License (ODbL) v1.0](https://opendatacommons.org/licenses/odbl/1-0/). Any rights in individual contents of the database are licensed under the [Database Contents License (DbCL) v1.0](https://opendatacommons.org/licenses/dbcl/1-0/).

The database uses Open Food Facts data, which is under the ODbL, so the whole database is a derivative database and is offered under the ODbL. The other sources allow this:

- USDA FoodData Central is in the public domain ([CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)).
- Ciqual is under the [Licence Ouverte 2.0 (Etalab)](https://www.etalab.gouv.fr/licence-ouverte-open-licence/), which allows reuse with attribution.

If you use or share this database, or a database made from it, credit the sources above and keep it under the ODbL.

## Contents

`foods.sqlite` is an SQLite database. Its `meta` table has the release, the source releases, the licence (`licence`), the credits (`credits`) and the download URL (`download_url`). The tables:

- `foods`: one row per food: a stable ID (`usda:<FDC id>`, `ciqual:<alim_code>` or `off:<barcode>`), the source, the English and French names, the brand (Open Food Facts only), and energy (kcal), protein, carbohydrates, fat, saturates, sugars, fibre (g) and sodium (mg) per 100 g or 100 ml. `micros` holds vitamins and minerals as JSON, keyed by USDA nutrient ID. `is_liquid` is 1 for drinks.
- `portions`: USDA portion sizes, in grams.
- `nutrients`: the name and unit of each `micros` key.
- `sources`: each source's language and region.
- `names` and `names_fts`: a full-text index of every food's names in every language, and its brands.

Open Food Facts is crowd-sourced. Values can have errors. The build leaves out products whose energy doesn't match their protein, carbohydrates, fat, fibre and alcohol within 15%.
