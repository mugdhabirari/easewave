# Survey instrument outline

This file records the structure of the EaseWave discovery survey (45 women,
SVIC 2025) and provides the template for adding the primary results.

## Instrument structure (by theme)

### Theme 1 — Pain relief
- How menstrual pain affects daily life (work, study, activities).
- What respondents currently use for relief, and how well it works.
- Where current options fall short.

### Theme 2 — Usability
- What makes an option usable in real life (setting, discretion, setup).
- Friction points with current products.
- Form-factor and control preferences for a wearable.

### Theme 3 — Personalization
- Desire for adjustable intensity and remembered preferences.
- Interest in combining relief modalities (TENS, heat) in one device.
- Willingness-to-pay signals for a personalized wearable.

## Results template

Add the real SVIC responses here. Suggested columns for a results CSV
(`survey-results.csv`, to be created from the original responses):

```csv
respondent_id,current_method,relief_satisfaction,top_frustration,usability_priority,personalization_interest,tens_heat_interest,price_expectation_usd
```

Summary statistics to compute once responses are added: counts and shares
per theme, top frustrations ranked, and the price-expectation distribution
against the $60–107 market band in `market-comps.csv`.

## Evidence note

No response data is included in this repository yet, deliberately: the
45 responses are primary SVIC materials, and this package does not
reconstruct them. The method, themes, and the decisions they drove are
documented in `../docs/01-customer-discovery.md` and
`../docs/02-product-requirements.md`.
