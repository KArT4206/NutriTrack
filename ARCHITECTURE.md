# Architecture (overview)

The code is private; this is a summary of how the system fits together.

| Layer | Technology |
|---|---|
| Server | Python 3.12, FastAPI, SQLAlchemy, SQLite; HTTPS on the local Wi-Fi |
| App | One web page (HTML/JS) for phones and laptops, using the phone camera |
| Vision | PyTorch on an Apple M5 laptop (MPS), about 2 s per tray photo |
| Access | Sign-in with roles (ward staff, doctor/dietitian, kitchen, admin) and an audit log of every action |

## One tray photo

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

## Food list

85 foods (pieces, cups or portions), plus any foods staff add. Calories are taken from INDB or IFCT; foods with no
table entry show "unknown" until the dietitian adds a recipe.
