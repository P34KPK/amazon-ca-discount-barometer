# Amazon.ca Real Discount Barometer (open data)

How many popular products on Amazon.ca are really discounted by at least 20%? This dataset gives one figure per day.

**Key figures, November 26 to December 25, 2026**

| Period | Products set aside (discount under 20%, or none) |
|---|---|
| Black Friday weekend, Nov 27 to 30 | 32% |
| December 1 to 8 | 54% on average |
| December 17 to 24 | 50% on average |
| December 25 | 51% (1,160 of 2,297 products) |

In plain words: on Black Friday weekend about 7 in 10 popular products we checked had a discount of 20% or more. In December it was about half.

Live figure, updated daily: https://goodeal.ca/en/discount-barometer (French: https://goodeal.ca/fr/barometre-des-rabais)

## File

`amazon-ca-discount-barometer.csv`, one row per day (Eastern Time):

| Column | Meaning |
|---|---|
| `date` | Day of the check |
| `products_examined` | Products found by about a hundred searches for popular items |
| `set_aside_under_20pct_or_no_discount` | Products with a discount under 20%, or none |
| `share_set_aside_pct` | Share set aside, rounded |
| `doubtful_list_price_over_70pct` | Discounts over 70% based only on a list price, counted separately |

## What it does not say

- It is a sample of popular products, not all of Amazon.ca, and the searches change with the season.
- A product set aside is not necessarily a "fake deal". Its discount is simply under 20%, or missing, that day.
- The same product can be checked on several days, so days do not add up.
- The file holds counts only: no Amazon prices, product names or images.

## Who makes it

[GOODEAL](https://goodeal.ca/en), a free bilingual site from Quebec, Canada, that lists Amazon.ca discounts of at least 20% and rechecks prices every 30 minutes. GOODEAL is an Amazon affiliate site: it may earn a commission on purchases, at no extra cost to buyers. It is not affiliated with or endorsed by Amazon beyond that program.

## Reuse

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit:

> GOODEAL, Amazon.ca Real Discount Barometer, https://goodeal.ca/en/discount-barometer

---

## En français

Combien de produits populaires d'Amazon.ca ont un rabais d'au moins 20 % ? Un chiffre par jour, du 26 novembre au 25 décembre 2026. Pendant la fin de semaine du Vendredi fou, 32 % des produits examinés étaient écartés (rabais de moins de 20 %, ou aucun). En décembre, c'est environ la moitié. Chiffre du jour, méthode et limites : https://goodeal.ca/fr/barometre-des-rabais
