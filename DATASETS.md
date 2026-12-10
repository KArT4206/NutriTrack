# Datasets and image counts

No dataset images are stored in this repository or the private code repository; all data is kept on the
development laptop. Counts below are the photos or dish crops actually used.

## Dish naming

| Dataset | Licence | Used for | Train | Test |
|---|---|---|---|---|
| Enhanced Indian Food Classification (SohlHealth) + Indian Foods / Massive Indian Food Dataset | CC BY 4.0 / CC0 | menu foods and unknown foods | 17,598 photos (48 dishes) | 1,945 photos (28 dishes): 599 menu-food, 790 unknown-food photos scored |
| Khana (O. Prabhu, 2025) | non-commercial research and education; image copyright not owned by Khana | 15 menu foods, unknown foods, 8 added dishes | 26,140 photos (sample of 24,902 + 5,725 for 8 extra dishes, train part) | 4,487 photos: 2,575 menu-food, 843 unknown-food photos scored |
| Roboflow "south indian food detection" v19 (Bharani) | CC BY 4.0 | South Indian dishes: sambar, poriyal, koozh, chutneys, egg, masala vada, appam, ghee rice, lemon rice … | 8,608 dish crops (31 dishes) | 2,258 dish crops: 1,463 menu-food, 490 unknown-food scored |
| Roboflow "My First Project" v2 (SOUTH INDIAN FOOD CLASSIFICATION), "food_detection" v3 (MadhumithaS), "FIR" v11 (xyz) | CC BY 4.0 | banana, curd, curd rice, coconut chutney, tomato chutney, bonda, appalam, pickle, sundal, puttu, raita, rasam, podi | 772 dish crops | 314 dish crops |

Notes:

- **Validation:** 20% of each training pool (fixed random seed) is held out to choose settings; test photos are
  scored only after a setting is chosen.
- **Roboflow augmentation:** the SIFC export triples its training photos with flips and rotations. Copies were
  reduced to one per source photo (2,531 removed).
- **Duplicates:** 84 photos from the three later Roboflow sets were near-duplicates (64-bit image fingerprint within
  6 bits) of a test photo or a v19 photo and were removed. Khana test photos were not checked this way.
- **Dish crops:** for Roboflow sets each labelled box is cut out with a 5% margin; boxes under 32 px are skipped.
- **Unknown foods:** dishes not on the menu are split in half by name; only the half no model saw is used to measure
  wrong names.

Dataset sizes as published: Enhanced Indian Food 14,378 train+validation and 1,026 test photos (43 classes); Indian
Foods 3,809 train and 961 test (15 classes); Khana 131,900 photos (80 dishes); Roboflow v19 8,353 photos and
10,885 boxes; SIFC 8,348 photos; food_detection 3,239; FIR 2,289.

## Other parts

| Dataset | Licence | Used for | Size |
|---|---|---|---|
| FoodSeg103 | Apache-2.0 | food segmentation; white-rice check | 4,983 train + 2,135 test photos |
| Nutrition5k | CC BY 4.0 | depth scale and plate-mass checks | 3,265 overhead dishes |
| INDB (Indian Nutrient Databank) | as published (Jaacks et al.) | kcal and protein of cooked recipes | 1,014 recipes |
| IFCT 2017 (ICMR-NIN) | © ICMR-NIN, local use | raw-ingredient composition | — |

## Foods with no photos yet (35)

sambar vada, rava kitchadi, kuska, kozhambu, veg kosthu, vadai curry, soya, chawli, mushroom masala, kadai veg, peas
masala, veg stew, kootu, avial, ennai kathirikai, potato chips, soup, peanut chutney, vadagam, vathal, kara boondi, red
banana, watermelon, dates, peanut barfi, kesari, veg puffs, jam bun, sweet potato, tapioca, lemon juice, nannari,
panagam, badam milk, watermelon juice. Photos labelled by hospital staff in the app are the planned source.
