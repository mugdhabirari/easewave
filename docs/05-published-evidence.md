# 05 — Published evidence behind the concept

## How to read this document

EaseWave rests on two kinds of evidence, kept separate on purpose:

- **Primary (mine):** a survey of 45 women at SVIC 2025 on usability, pain
  relief, and personalization, translated into requirements
  ([01-customer-discovery.md](01-customer-discovery.md)). The original
  response-level data is not available, so this package documents the
  method, themes, and decisions — it does not reconstruct responses.
- **Secondary (published):** peer-reviewed research found online in
  December 2026, summarized below with sources. It sizes the problem,
  tests whether TENS and heat actually help, and shows the unmet need a
  non-drug wearable would serve. It backs the concept; it is never
  presented as my survey results.

Machine-readable version: [`../data/published-evidence.csv`](../data/published-evidence.csv).

---

## 1. The problem is large

- Primary dysmenorrhea affects **50% to 90%** of menstruating individuals
  (Ahmed et al., *Medicine*, 2026).
- Across large community studies, dysmenorrhea prevalence ranges from
  **16% to 91%** in women of reproductive age, with severe pain in
  **2%–29%** (Ju, Jones & Mishra, *Epidemiologic Reviews*, 2014).
- A 2025 systematic review and meta-analysis of 336 studies across 70
  countries pooled worldwide dysmenorrhea prevalence at **71.3%**
  (95% CI 68.7%–73.8%), with very high heterogeneity and low certainty —
  a big problem, measured imprecisely (*PAIN*, 2025).
- Among young women under 25, dysmenorrhea affects **around three
  quarters** (Armour et al., *PLoS ONE*, 2019).

**So what:** even the conservative end of these ranges describes a
mass-market, recurring problem — monthly, for years.

## 2. People already self-manage — and often without enough relief

From Armour et al. (2019), a systematic review and meta-analysis of
**12,526 young women** (24 studies):

- **55%** used self-care for period pain; **51.8%** used
  non-pharmaceutical options and **48%** pharmaceutical ones.
- Paracetamol, the most common analgesic (28.7%), **did not always provide
  sufficient relief in almost half** of those using it.
- Only **11%** had seen a medical doctor for their period pain.

From a 2025 cross-sectional survey of 202 female medical students at KEMU
(*BMC Women's Health*):

- **76.7%** experienced dysmenorrhea; **68.8%** used complementary and
  alternative therapies — bed rest and **hot compresses (53.6%)** were the
  most used.
- Reasons for choosing non-drug therapies: **reduce the need for
  analgesics (58%)** and **safety (38.3%)**.
- **84.1%** agreed long-term painkiller use causes stomach ulcers or
  kidney damage — a perception that shapes product choice whether or not
  every respondent had experienced harm.
- NSAIDs are first-line but **fail to provide analgesia in about 18%** of
  women (figure cited in Yuan et al., *Frontiers in Medicine*, 2026).

**So what:** the behavior EaseWave is designed for — at-home, non-drug
relief, with heat already a top choice — is the majority behavior. The gap
is effectiveness and usability, not awareness.

## 3. TENS: promising evidence, honestly stated

- Ahmed et al. (2026), 13 RCTs, **779 patients**: TENS significantly
  reduced pain scores (VAS mean difference **−1.97**, p = .0009),
  prolonged relief (SMD 0.78), and reduced ibuprofen use (MD −1.29).
  No significant difference on Brief Pain Inventory scores.
- Benduch et al. (2026), 9 RCTs, **530 women**: significantly fewer women
  needed pain medication after TENS vs. placebo (**RR 0.43**) and relief
  lasted longer; pooled pain-intensity difference was not significant.
  Authors urge cautious interpretation.
- An earlier meta-analysis (2022) found TENS more effective than sham
  TENS for pain (SMD 1.384, p = .002) and described it as safe and
  well-tolerated.

**So what:** TENS has a real, replicated signal for pain relief and
reduced medication use, with heterogeneous protocols and low-to-moderate
certainty. That supports including TENS — and supports EaseWave's
personalization requirement, since effective settings vary by person.

## 4. Heat: comparable to NSAIDs in trials, with fewer adverse effects

- Yuan et al. (2026), 57 RCTs, **5,359 participants**: vs. no treatment,
  heat reduced pain by **−1.85 cm** on a 10-cm scale after 3 months and
  **−3.52 cm** within 24 hours. Vs. NSAIDs, heat provided comparable or
  slightly superior relief (**−1.10 cm**) with a lower risk of adverse
  effects (**RR 0.30**).
- Jo & Lee (2018), 6 RCTs: heating pads beat analgesic medication on pain
  severity (SMD **−0.72**) and beat no treatment (MD **−4.04** VAS), on
  small samples.
- Heat is already a common coping method, used by **36.5%–50%** in studies
  cited by Jo & Lee.

**So what:** heat is the evidence-backed, already-adopted half of
EaseWave. Pairing it with TENS in one wearable targets the two
non-drug modalities with the strongest trial support.

## 5. What this means for EaseWave's requirements

| Requirement (from my survey themes) | Published-evidence support |
|---|---|
| Pain relief without relying only on medication | NSAIDs fail ~18%; paracetamol insufficient for ~half its users; TENS and heat each show significant pain reduction in meta-analyses |
| Usability in real life | 55% already self-manage; only 11% see a doctor — relief must work at home, at work, without a clinic |
| Personalization | TENS effects vary by protocol and person; heat response is individual — adjustable, remembered settings are a functional need, not a feature |
| TENS + heat in one wearable | The two modalities with the strongest non-drug evidence; market converging on the same pairing ($60–107 band) |
| Replacement pads as recurring revenue | Consumable interface matches how TENS devices already monetize (~$12–14/pack) |

## 6. Honest limits

- Published studies cover different populations (often students, often
  under 25); my SVIC survey covered 45 women. Neither substitutes for the
  other.
- TENS and heat evidence is heterogeneous; certainty is low to moderate.
  EaseWave is a concept validated by discovery and competition judging —
  not a clinically proven device. The next validation step is prototype
  usability testing against the original three themes.
- Prevalence estimates vary widely by definition and population; ranges
  are reported here instead of a single headline number.

## Sources

1. Ahmed MJ et al. Transcutaneous electrical nerve stimulation for
   treatment of primary dysmenorrhea: a systematic review and
   meta-analysis of randomized controlled trials. *Medicine (Baltimore)*.
   2026;105(10):e48007. https://pubmed.ncbi.nlm.nih.gov/41790650/
2. Benduch M et al. Is TENS an effective physical monotherapy for primary
   dysmenorrhea? A systematic review and meta-analysis. *Pain Management*.
   2026;16(3):235–243. http://pubmed.ncbi.nlm.nih.gov/41383135/
3. The effect of TENS for pain relief in women with primary dysmenorrhea:
   a systematic review and meta-analysis. *Explore*. 2022;18(1):108–113.
   https://pubmed.ncbi.nlm.nih.gov/32917532/
4. Yuan D et al. Heat therapy for primary dysmenorrhea: a systematic
   review and meta-analysis. *Frontiers in Medicine*. 2026;12:1730505.
   DOI: 10.3389/fmed.2025.1730505
5. Jo J, Lee SH. Heat therapy for primary dysmenorrhea: a systematic
   review and meta-analysis of its effects on pain relief and quality of
   life. *Scientific Reports*. 2018;8:16294.
   DOI: 10.1038/s41598-018-34303-z
6. Armour M et al. Self-care strategies and sources of knowledge on
   menstruation in 12,526 young women with dysmenorrhea: a systematic
   review and meta-analysis. *PLoS ONE*. 2019;14(7):e0220103.
   https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0220103
7. Ju H, Jones M, Mishra G. The prevalence and risk factors of
   dysmenorrhea. *Epidemiologic Reviews*. 2014;36:104–113.
   https://pubmed.ncbi.nlm.nih.gov/24284871/
8. Worldwide prevalence of dysmenorrhea: a systematic review and
   meta-analysis across 70 countries. *PAIN*. 2025.
   DOI: 10.1097/j.pain.0000000000003768
9. Perception of university students about the use of painkillers, other
   remedies and lifestyle modifications for primary dysmenorrhea: a
   cross-sectional study at KEMU. *BMC Women's Health*. 2025.
   https://link.springer.com/article/10.1186/s12905-025-03777-1
