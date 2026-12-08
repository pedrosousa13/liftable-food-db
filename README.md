# Liftable food database

This repo publishes `foods.sqlite`, the food database inside the Liftable iPhone app. The app searches it offline when you log food. Each release has one database file, tagged by the date of its Open Food Facts export, with a letter after it for a later release from the same export, such as `fooddb-2026-12-06` or `fooddb-2026-11-30b`. Download it from [Releases](https://github.com/pedrosousa13/liftable-food-db/releases).

The database holds only data from the public sources below. It holds no user data.

## Sources

- **USDA FoodData Central**: Foundation Foods (CSV release 2026-04-30), SR Legacy (CSV release 2018-04) and the "NFS" and "NS as to" defaults of FNDDS 2021-2023 (survey foods CSV release 2024-10-31). Data from USDA FoodData Central, https://fdc.nal.usda.gov. USDA Food and Nutrient Database for Dietary Studies (FNDDS) 2021-2023, FoodData Central Survey foods (CC0 1.0).
- **Ciqual 2025**: Anses. 2025. Table de composition nutritionnelle des aliments Ciqual, https://ciqual.anses.fr.
- **CoFID 2021** (UK): Contains public sector information licensed under the Open Government Licence v3.0: Public Health England. 2021. McCance and Widdowson's The Composition of Foods Integrated Dataset, https://www.gov.uk/government/publications/composition-of-foods-integrated-dataset-cofid.
- **Swiss Food Composition Database V 7.1**: Federal Food Safety and Veterinary Office FSVO, https://naehrwertdaten.ch.
- **BLS 4.0** (Germany): Max Rubner-Institut (2025): Bundeslebensmittelschlüssel (BLS), Version 4.0, Deutsche Nährstoffdatenbank, https://doi.org/10.25826/Data20251217-134202-0. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Adapted: a selection of its nutrients, some converted to other units.
- **Matvaretabellen 2026** (Norway): The Norwegian Food Composition Table 2026. The Norwegian Food Safety Authority. www.matvaretabellen.no. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Adapted: a selection of its nutrients, some converted to other units.
- **Fineli release 20** (Finland): Finnish Institute for Health and Welfare (THL), Fineli, https://fineli.fi. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Adapted: a selection of its nutrients, some converted to other units, its names in sentence case and its energy in kcal.
- **Open Food Facts**: a subset of the export of 2026-12-06, with the most scanned products sold in Europe that have energy, protein, carbohydrates and fat per 100 g or 100 ml. Data from Open Food Facts, https://openfoodfacts.org.

USDA, Anses, the UK government, FSVO, the Max Rubner-Institut, the Norwegian Food Safety Authority, THL and Open Food Facts don't endorse Liftable.

## Licence

This database is made available under the [Open Database License (ODbL) v1.0](https://opendatacommons.org/licenses/odbl/1-0/). Any rights in individual contents of the database are licensed under the [Database Contents License (DbCL) v1.0](https://opendatacommons.org/licenses/dbcl/1-0/).

The database uses Open Food Facts data, which is under the ODbL, so the whole database is a derivative database and is offered under the ODbL. The other sources allow this:

- USDA FoodData Central is in the public domain ([CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)).
- Ciqual is under the [Licence Ouverte 2.0 (Etalab)](https://www.etalab.gouv.fr/licence-ouverte-open-licence/), which allows reuse with attribution.
- CoFID is under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/), which allows reuse with attribution and is compatible with CC BY 4.0 and ODC-BY.
- The Swiss Food Composition Database may be used free of charge, also commercially, with the source acknowledged ([terms](https://naehrwertdaten.ch/en/downloads/)).
- BLS, Matvaretabellen and Fineli are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), which allows sharing and adapting with attribution. Their contents in this database stay under CC BY 4.0.

If you use or share this database, or a database made from it, credit the sources above and keep it under the ODbL.

## Contents

`foods.sqlite` is an SQLite database. Its `meta` table has the release, the source releases, the licence (`licence`), the credits (`credits`) and the download URL (`download_url`). The tables:

- `foods`: one row per food: a stable ID (`usda:<FDC id>`, `ciqual:<alim_code>`, `cofid:<food code>`, `swiss:<ID>`, `bls:<BLS code>`, `matvaretabellen:<food ID>`, `fineli:<FOODID>` or `off:<barcode>`), the source, the English, French, German and Italian names, the brand (Open Food Facts only), and energy (kcal), protein, carbohydrates, fat, saturates, sugars, fibre (g) and sodium (mg) per 100 g or 100 ml. `micros` holds vitamins and minerals as JSON, keyed by USDA nutrient ID. `is_liquid` is 1 for drinks. `weight` is the app's search weight for the food (null for 1; 0 for FNDDS's foods, which only a typed meal's rows search).
- `portions`: portion sizes in grams, from USDA (FNDDS included), Matvaretabellen and Fineli.
- `nutrients`: the name and unit of each `micros` key.
- `sources`: each source's language, region and search weight.
- `names` and `names_fts`: a full-text index of every food's names in every language, its brands, the Norwegian names of Matvaretabellen's foods, the Finnish and Swedish names of Fineli's foods, and Portuguese names for some plain foods (such as "ovo" and "ovos" for a raw egg).
- `tokens`: every word of that index, with the number of index rows that have it. The app uses it to correct typos in a search. Some words of the Portuguese names are listed as more frequent than they are, just enough that the app never corrects them.

Open Food Facts is crowd-sourced. Values can have errors. The build leaves out products whose energy doesn't match their protein, carbohydrates, fat, fibre and alcohol within 15%.
