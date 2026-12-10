# Changelog (dish naming)

Accuracy = menu foods named right on the Indian / Khana test photos; "unknown" = unknown foods wrongly named.

## 8 Dec 2026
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

## Rejected after testing
- Qwen2.5-VL-7B as the namer: right when named 58.5%, unknown foods named 82%.
- Mirrored/zoomed copies of each crop: +0.3 points for 3× the time.
- Training the head on 3,000 extra Khana paneer photos; lower paneer cutoffs.
