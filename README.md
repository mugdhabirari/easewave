# EaseWave — a TENS + heat wearable for menstrual pain

**Silicon Valley Innovation Challenge 2025 · 2nd place among ~150 teams**

**Live site:** https://mugdhabirari.github.io/easewave/ ·
**Repository:** https://github.com/mugdhabirari/easewave

EaseWave is a women's health product concept built from customer discovery,
not from a feature list. I surveyed 45 women about menstrual pain management,
turned what they said about usability, pain relief, and personalization into
product requirements for a wearable that combines TENS with heat, then
developed the positioning, proposed pricing, and commercialization plan.

This repository is the proof package for that work: the discovery method,
the requirements it produced, the market evidence behind the pricing, and
the commercialization thinking — organized the way I would hand it to a
product team.

**By:** Mugdha Birari · BPharm, University of Mumbai · MS Biotechnology,
San Jose State University · Product Development Intern, Veracyte
(Afirma, Prosigna)

---

## The problem

Menstrual pain management options leave gaps for the people who live with
them. EaseWave set out to close that gap with a product shaped by users:
what relief actually feels like, what makes a device usable in real life,
and how much personalization people want.

## What I did — the full loop

1. **Customer discovery** — surveyed 45 women on menstrual pain management
   needs, focused on three themes: usability, pain relief, and
   personalization. → [docs/01-customer-discovery.md](docs/01-customer-discovery.md)
2. **Findings → requirements** — translated the survey findings into
   product requirements for a TENS + heat wearable designed around
   personalization. → [docs/02-product-requirements.md](docs/02-product-requirements.md)
3. **Positioning & pricing** — developed product positioning and proposed
   pricing, grounded in the market band where TENS+heat devices sell today
   ($60–107). → [docs/03-positioning-pricing.md](docs/03-positioning-pricing.md)
4. **Commercialization** — built the commercialization plan, including the
   replacement-pad recurring-revenue layer. → [docs/04-commercialization.md](docs/04-commercialization.md)
5. **Outcome** — 2nd place among approximately 150 teams at the Silicon
   Valley Innovation Challenge 2025.

## Why the concept holds up

The TENS + heat pairing and the personalization came directly out of the
survey findings. Published research backs each half of the pairing:

- **Problem size:** primary dysmenorrhea affects 50–90% of menstruating
  individuals; in a meta-analysis of 12,526 young women, 51.8% already
  used non-pharmaceutical self-care and paracetamol gave insufficient
  relief to almost half its users.
- **TENS:** a 2026 meta-analysis of 13 RCTs (779 patients) found
  significant pain reduction (VAS −1.97) and reduced ibuprofen use.
- **Heat:** a 2026 meta-analysis of 57 RCTs (5,359 participants) found
  heat comparable or slightly superior to NSAIDs, with fewer adverse
  effects (RR 0.30).

Full evidence review with sources and honest limits:
[docs/05-published-evidence.md](docs/05-published-evidence.md).

The market has since converged on the same pairing: TENS+heat devices
sell today in a $60–107 band (Beurer EM50 ~$60; Myoovi 2.0 $107), below
the $120–150 TENS-only premium tier (Livia, Ovira), with replacement gel
pads (~$12–14/pack) as the recurring-revenue layer. Market data with
sources: [data/market-comps.csv](data/market-comps.csv).

## What this shows

- **Consumer discovery:** primary research with real users (45 women),
  turned into requirements — not desk research.
- **Product judgment:** requirements traced back to user themes, with
  tradeoffs made explicit.
- **Go-to-market thinking:** positioning, pricing, and commercialization
  alongside the concept.
- **Competitive validation:** 2nd of ~150 teams at SVIC 2025.

## How it fits next to Concordance

One positioning — *product person with science depth* — two modules.
[Concordance](https://concordance-ten.vercel.app) shows clinical depth and
evidence discipline. EaseWave shows consumer discovery and go-to-market.
I lead with EaseWave for patient-facing, women's-health, and
consumer-health roles; with Concordance for clinical, diagnostics, and
data roles.

## Repository guide

| File | What it is |
|---|---|
| `docs/01-customer-discovery.md` | Survey method, themes, and how findings were used |
| `docs/02-product-requirements.md` | Requirements traced to discovery themes |
| `docs/03-positioning-pricing.md` | Positioning and pricing against real market comps |
| `docs/04-commercialization.md` | Commercialization plan outline |
| `docs/05-published-evidence.md` | Peer-reviewed evidence: problem size, TENS, heat, unmet need |
| `data/market-comps.csv` | Competitor pricing data with sources (checked Dec 1, 2026) |
| `data/published-evidence.csv` | Published-evidence metrics with sources |
| `data/survey-instrument.md` | Survey instrument outline + results template |
| `docs/index.html` | One-page portfolio site, live at mugdhabirari.github.io/easewave |

## A note on evidence

Every number in this repository comes from my SVIC 2025 work, the sourced
market check dated Dec 1, 2026, or the peer-reviewed sources in
`docs/05-published-evidence.md` — each labeled as such. The original
response-level survey data is not available, so the discovery docs record
method, themes, and decisions without reconstructing responses, and the
published evidence is never presented as my survey results.
