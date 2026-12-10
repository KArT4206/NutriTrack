# NutriTrack: dish recognition for hospital meal trays

> **Documentation only.** This repository describes the project, the data it was built on and the accuracy measured
> so far. The source code is kept in a private repository and is not published here.

NutriTrack is a hospital meal-tracking app. Ward staff photograph each patient's tray when it is served and when it
comes back. The app names the dishes on the tray, estimates portions and leftovers, and reports intake to the
dietitian and food waste to the kitchen. This page covers the **dish recognition** part: which foods it can name,
what data it learned from, and how accurate it is on held-out photos.

- Contents: [Results per dish](#results-dish-naming-accuracy-per-dish) · [Datasets and image counts](#datasets-and-image-counts) · [Architecture](#architecture-overview) · [Changelog](#changelog-dish-naming) · [Data handling](#data-handling-notes)

**Status (10 Dec 2026):** working test system on one laptop. Not clinically validated. All accuracy figures are on
public labelled photos; no real hospital trays have been scored yet.

## Headline accuracy (live model, test photos never used for training)

| Test set | Photos (menu foods / unknown foods) | Menu foods named right | Right when it names a dish | Unknown foods wrongly named |
|---|---|---|---|---|
| Indian food photos (2 public sets) | 599 / 790 | **88.6%** | 99.3% | 10.3% |
| Khana (Indian dishes, web photos) | 2,575 / 843 | **83.3%** | 98.6% | 14.7% |
| South Indian (Roboflow v19, dish boxes) | 1,463 / 490 | **71.7%** | 95.2% | 3.2% |
| Three more Roboflow sets (dish boxes) | 314 / — | **41.4%** | 70.7% | — |

"Named right" counts a dish as right only when the app names it **and** the name is correct. When the app is unsure
it names nothing and shows staff its top guesses instead, so most errors are a missing name rather than a wrong one.

### How it improved on 8 Dec 2026

| Test set | Start of day | End of day |
|---|---|---|
| Indian food photos | 66.4% | 88.6% |
| Khana | 25.9% | 83.3% |
| South Indian (Roboflow v19) | 45.7%* | 71.7% |

\* first measured mid-day, after the switch to SigLIP.

## What it can name

85 foods are on the app's list, and staff can add more. **50 have training photos**; the other 35 are named from a
text description only and their accuracy is not measured. See [Results per dish](#results-dish-naming-accuracy-per-dish) for every dish.

Strong (≥ 85% on at least one test set): idli, dosa, poori, biryani, dal, paneer masala (Indian set), pani puri,
samosa, chapati, medu vada, masala vada, idiyappam, Mysore pak, buttermilk, egg, egg thokku, white rice, appam,
ghee rice, sambar rice, pongal, paniyaram, poha.

Good (80–84%): sambar, lemon rice, uttapam, aloo peas, bhel puri, kurma, banana.

Weak or not yet learned: kara chutney, koozh, appalam, pickle, raita, sundal, rasam, podi (0–11%), curd (35%),
tomato chutney (46%), coconut chutney (50–56%), paneer masala on Khana (62%).

## Models

| Part | Model | Licence |
|---|---|---|
| Dish naming (zero-shot) | SigLIP base, patch16-224 | Apache-2.0 |
| Image features for the trained heads | SigLIP + OpenAI CLIP ViT-B/32 and ViT-B/16 | Apache-2.0 / MIT |
| Trained heads | Logistic regression on those features; combined so each food is named by the head that was best for it | — |
| Food regions | Segmenter trained on FoodSeg103; YOLO11s-seg for counting pieces | Apache-2.0 data / AGPL-3.0 model |
| Calories | INDB (Indian Nutrient Databank) and IFCT 2017 tables only; never estimated from the photo | local use |

Runs on an Apple M5 laptop (PyTorch, MPS), about 2 seconds per tray photo.

## How results were measured

- Every photo set is split into train / validation / test. Settings are chosen on validation photos only, then
  scored on test photos.
- A change goes live only if it does not lower accuracy on the Indian or Khana test sets and does not make the app
  name unknown foods more often. Two small exceptions were accepted by the project owner and are marked in
  [Changelog](#changelog-dish-naming).
- Unknown foods (dishes not on the menu) are split in half by name. One half may be used in training as "other";
  wrong names are scored only on the half no model has seen.
- New photo sets were checked against all test photos with image fingerprints; 84 near-duplicates were removed.
- The test sets were reused for several decisions on 8 Dec 2026 (up to four times), so the latest figures are
  somewhat optimistic.

## Limitations

- All test photos are public web or phone photos, not hospital trays. Accuracy on real trays is **unknown**.
- Single-dish crops are easier than a full thali: touching foods can merge into one region.
- 35 foods on the list have no photos at all; for those, staff labelling in the app is the planned source.
- Portion (grams) and leftover estimates are not covered here and have not been validated against a scale.

## Credits

Data: Enhanced Indian Food Classification (SohlHealth, CC BY 4.0) · Indian Foods / The Massive Indian Food Dataset
(CC0) · Khana (O. Prabhu, 2025, arXiv:2509.06006; non-commercial research use, used locally only) · Roboflow
Universe sets, all CC BY 4.0: "south indian food detection" v19 (Bharani), "My First Project" v2 (SOUTH INDIAN FOOD
CLASSIFICATION), "food_detection" v3 (MadhumithaS), "FIR" v11 (xyz) · FoodSeg103 (Apache-2.0) · Nutrition5k
(CC BY 4.0) · INDB (Jaacks et al.) and IFCT 2017 (ICMR-NIN) nutrient tables. Models: SigLIP (Google), CLIP (OpenAI),
YOLO11 (Ultralytics), Depth Anything V2. No dataset images are included in this repository.

---

## Results: dish naming accuracy per dish

All numbers are on **test** photos that were never used for training or for choosing settings. "Named right" means the
app gave a name and it was correct; an unsure app gives no name (staff then pick from its top guesses).

Live model: SigLIP zero-shot + trained heads, combined (live since 8 Dec 2026). "Start of day" is the CLIP-only
model live on the morning of 8 Dec 2026 (measured on a slightly smaller Khana test set).

### Indian food photos (Enhanced Indian Food + Indian Foods)

Overall: named right **88.6%**, right when named 99.3%, unknown foods wrongly named 10.3%.

| Dish | Start of day | Now |
|---|---|---|
| biryani | 83% | 94% |
| chapati | 76% | 84% |
| dal | 34% | 87% |
| dosa | 75% | 85% |
| idli | 83% | 95% |
| paneer masala | 55% | 88% |
| pani puri | 77% | 96% |
| samosa | 78% | 85% |

### Khana

Overall: named right **83.3%**, right when named 98.6%, unknown foods wrongly named 14.7%.

| Dish | Start of day | Now |
|---|---|---|
| aloo peas | 2% | 80% |
| bhel puri | 3% | 81% |
| biryani | 20% | 81% |
| buttermilk | 2% | 94% |
| channa | 12% | 79% |
| chapati | 65% | 90% |
| dosa | 53% | 77% |
| egg thokku | 0% | 90% |
| idiyappam | 0% | 95% |
| idli | 54% | 73% |
| kurma | 0% | 82% |
| medu vada | 3% | 96% |
| mysorepak | 0% | 100% |
| paneer masala | 28% | 62% |
| pani puri | 63% | 92% |
| paniyaram | 0% | 92% |
| payasam | 12% | 79% |
| poha | 15% | 86% |
| pongal | 0% | 89% |
| poori | 23% | 95% |
| samosa | 75% | 83% |
| uttapam | 1% | 83% |

### South Indian (Roboflow v19)

Overall: named right **71.7%**, right when named 95.2%, unknown foods wrongly named 3.2%.

| Dish | Start of day | Now |
|---|---|---|
| appam |  | 95% |
| biryani |  | 85% |
| coconut chutney |  | 50% |
| coriander chutney |  | 65% |
| dosa |  | 92% |
| egg |  | 100% |
| ghee rice |  | 86% |
| idli |  | 86% |
| kara chutney |  | 0% |
| koozh |  | 0% |
| kozhukattai |  | 27% |
| lemon rice |  | 83% |
| masala vada |  | 99% |
| medu vada |  | 86% |
| paneer masala |  | 33% |
| pongal |  | 91% |
| poriyal |  | 76% |
| sambar |  | 81% |
| sambar rice |  | 86% |
| white rice |  | 95% |

### Three more Roboflow sets

Overall: named right **41.4%**, right when named 70.7%, unknown foods wrongly named —.

| Dish | Start of day | Now |
|---|---|---|
| appalam |  | 0% |
| banana |  | 81% |
| bonda |  | 11% |
| coconut chutney |  | 56% |
| curd |  | 35% |
| curd rice |  | 62% |
| pickle |  | 0% |
| podi |  | 0% |
| puttu |  | 70% |
| raita |  | 0% |
| rasam |  | 0% |
| sundal |  | 0% |
| tomato chutney |  | 46% |

### Test photo counts

| Test set | Menu-food photos | Unknown-food photos |
|---|---|---|
| Indian food photos | 599 | 790 |
| Khana | 2,575 | 843 |
| South Indian (Roboflow v19) | 1,463 | 490 |
| Three more Roboflow sets | 314 | — |

Some Roboflow dishes have very few test photos (koozh 1, podi 1, rasam 4, curd rice 8, bonda 9), so their percentages
are rough. Kozhukattai is tested but not on the menu (3–27%).

---

## Datasets and image counts

No dataset images are stored in this repository or the private code repository; all data is kept on the
development laptop. Counts below are the photos or dish crops actually used.

### Dish naming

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

### Other parts

| Dataset | Licence | Used for | Size |
|---|---|---|---|
| FoodSeg103 | Apache-2.0 | food segmentation; white-rice check | 4,983 train + 2,135 test photos |
| Nutrition5k | CC BY 4.0 | depth scale and plate-mass checks | 3,265 overhead dishes |
| INDB (Indian Nutrient Databank) | as published (Jaacks et al.) | kcal and protein of cooked recipes | 1,014 recipes |
| IFCT 2017 (ICMR-NIN) | © ICMR-NIN, local use | raw-ingredient composition | — |

### Foods with no photos yet (35)

sambar vada, rava kitchadi, kuska, kozhambu, veg kosthu, vadai curry, soya, chawli, mushroom masala, kadai veg, peas
masala, veg stew, kootu, avial, ennai kathirikai, potato chips, soup, peanut chutney, vadagam, vathal, kara boondi, red
banana, watermelon, dates, peanut barfi, kesari, veg puffs, jam bun, sweet potato, tapioca, lemon juice, nannari,
panagam, badam milk, watermelon juice. Photos labelled by hospital staff in the app are the planned source.

---

## Architecture (overview)

The code is private; this is a summary of how the system fits together.

| Layer | Technology |
|---|---|
| Server | Python 3.12, FastAPI, SQLAlchemy, SQLite; HTTPS on the local Wi-Fi |
| App | One web page (HTML/JS) for phones and laptops, using the phone camera |
| Vision | PyTorch on an Apple M5 laptop (MPS), about 2 s per tray photo |
| Access | Sign-in with roles (ward staff, doctor/dietitian, kitchen, admin) and an audit log of every action |

### One tray photo

1. **Find dish regions.** A food segmenter trained on FoodSeg103 marks food pixels; each connected region becomes one
   dish. YOLO11s-seg (fine-tuned on FoodSeg103) only counts pieces such as idli or vada inside a dish.
2. **Name each dish.**
   - SigLIP base compares the dish with a text description of every food on the list (zero-shot).
   - Small trained heads (logistic regression on SigLIP + CLIP ViT-B/32 + ViT-B/16 features) add what they learned
     from photos. Three heads are combined: each food is named by the head that was measured best for it.
   - Each food has its own confidence cutoff, chosen on validation photos so that names stay about 97% or more right.
   - Dishes that staff have already labelled in the app are also matched, so naming improves without retraining.
   - If no food passes its cutoff, the app names nothing and shows staff its top 3 guesses.
3. **Portions, leftovers and kcal** are estimated by further steps that are not described in this public
   documentation. kcal values come only from the INDB and IFCT 2017 tables or a dietitian-approved hospital recipe.

### Food list

85 foods (pieces, cups or portions), plus any foods staff add. Calories are taken from INDB or IFCT; foods with no
table entry show "unknown" until the dietitian adds a recipe.

---

## Changelog (dish naming)

Accuracy = menu foods named right on the Indian / Khana test photos; "unknown" = unknown foods wrongly named.

### 8 Dec 2026
- **Start of day:** two CLIP models, zero-shot + one trained head. Indian 66.4%, Khana 25.9%.
- **Gated head on Khana photos:** 21 foods. Khana 38.4% → 50.1%.
- **Per-food cutoffs (option B):** Indian 73.0%, Khana 62.0%.
- **Visual descriptions for 5 weak dishes:** Indian 74.0%, Khana 65.7%. *Accepted with about 1 point more unknown
  foods wrongly named (owner's decision).*
- **SigLIP zero-shot + SigLIP/CLIP head:** Indian 89.1%, Khana 83.7%; unknown 10.0% / 14.1%. Every dish improved.
- **White rice cutoff 0.25:** FoodSeg103 rice regions named white rice 13.0% → 28.6%, no other food named white rice.
- **New dishes:** uttapam, poha, paniyaram, then appam, lemon rice, ghee rice (85 foods).
- **Roboflow South Indian photos (combined heads):** South Indian test 45.7% → 70.2% (sambar 0 → 81%, poriyal 0 →
  76%, sambar rice 3 → 86%, masala vada 29 → 99%). Khana −0.2 points (idli 75 → 73%). *Accepted as a small exception
  (owner's decision).* An earlier all-Roboflow version was rejected: it raised unknown-food errors on the Indian test.
- **Three more Roboflow sets for 5 foods:** banana 22 → 81%, curd rice 12 → 62%, coconut chutney 21 → 56%, tomato
  chutney 0 → 46%, curd 2 → 35%; Indian and Khana unchanged. A first version was rejected because sambar fell to 0%
  (confused with new rasam photos). The 5-food list was chosen after that test, so this result is less certain.

### Rejected after testing
- Qwen2.5-VL-7B as the namer: right when named 58.5%, unknown foods named 82%.
- Mirrored/zoomed copies of each crop: +0.3 points for 3× the time.
- Training the head on 3,000 extra Khana paneer photos; lower paneer cutoffs.

---

## Data handling notes

- This repository holds documentation only: no source code, no model files, no dataset images, no patient data.
- The test system uses test patient IDs only; no real patient photos have been processed.
- Datasets are used under their licences (see Datasets and image counts above). Khana is used for non-commercial research only and is not
  redistributed; any commercial deployment would need other data in its place.
- INDB and IFCT nutrient tables are used locally and are not redistributed.
- Known test-only shortcuts in the private build (all test accounts are admin; admin can switch user) must be removed
  before any real use.
