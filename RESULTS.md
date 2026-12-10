# Results: dish naming accuracy per dish

All numbers are on **test** photos that were never used for training or for choosing settings. "Named right" means the
app gave a name and it was correct; an unsure app gives no name (staff then pick from its top guesses).

Live model: SigLIP zero-shot + trained heads, combined (live since 8 Dec 2026). "Start of day" is the CLIP-only
model live on the morning of 8 Dec 2026 (measured on a slightly smaller Khana test set).

## Indian food photos (Enhanced Indian Food + Indian Foods)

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

## Khana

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

## South Indian (Roboflow v19)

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

## Three more Roboflow sets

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

## Test photo counts

| Test set | Menu-food photos | Unknown-food photos |
|---|---|---|
| Indian food photos | 599 | 790 |
| Khana | 2,575 | 843 |
| South Indian (Roboflow v19) | 1,463 | 490 |
| Three more Roboflow sets | 314 | — |

Some Roboflow dishes have very few test photos (koozh 1, podi 1, rasam 4, curd rice 8, bonda 9), so their percentages
are rough. Kozhukattai is tested but not on the menu (3–27%).
