# NutriTrack: dish recognition for hospital meal trays

> **Documentation only.** This repository describes the project, the data it was built on and the accuracy measured
> so far. The source code is kept in a private repository and is not published here.

NutriTrack is a hospital meal-tracking app. Ward staff photograph each patient's tray when it is served and when it
comes back. The app names the dishes on the tray, estimates portions and leftovers, and reports intake to the
dietitian and food waste to the kitchen. This page covers the **dish recognition** part: which foods it can name,
what data it learned from, and how accurate it is on held-out photos.

- Website: https://kart4206.github.io/NutriTrack/
- Detailed numbers: [RESULTS.md](RESULTS.md) · Data and image counts: [DATASETS.md](DATASETS.md) ·
  System overview: [ARCHITECTURE.md](ARCHITECTURE.md) · History: [CHANGELOG.md](CHANGELOG.md) ·
  Data handling: [SECURITY.md](SECURITY.md)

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
text description only and their accuracy is not measured. See [RESULTS.md](RESULTS.md) for every dish.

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
  [CHANGELOG.md](CHANGELOG.md).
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
