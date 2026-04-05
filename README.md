# Pet Health Optimizer

> A veterinary-science reference for calculating nutritional requirements, energy needs, and health metrics for dogs and cats. All formulas sourced from peer-reviewed literature, WSAVA guidelines, and AAFCO/NRC standards.

Built for pet owners who want to go deeper than feeding-label guidelines, veterinary nutritionists cross-referencing handbooks, and developers building pet health tools. Every formula includes its source and stated validity range.

**Last updated:** 2026-03-31 · Maintained quarterly.

---

## Contents

- [Energy Requirements](#energy-requirements)
  - [Resting Energy Requirement (RER)](#resting-energy-requirement-rer)
  - [Daily Energy Requirement (DER)](#daily-energy-requirement-der)
  - [Life Stage Multipliers](#life-stage-multipliers)
- [Body Condition Scoring](#body-condition-scoring)
  - [BCS 9-Point Scale (Dogs)](#bcs-9-point-scale-dogs)
  - [BCS 9-Point Scale (Cats)](#bcs-9-point-scale-cats)
  - [Muscle Condition Score (MCS)](#muscle-condition-score-mcs)
- [Macronutrient Requirements](#macronutrient-requirements)
  - [Protein](#protein)
  - [Fat](#fat)
  - [Carbohydrates & Fibre](#carbohydrates--fibre)
- [Micronutrients & Key Minerals](#micronutrients--key-minerals)
  - [Calcium & Phosphorus](#calcium--phosphorus)
  - [Essential Vitamins](#essential-vitamins)
  - [Taurine (Cats)](#taurine-cats)
- [Hydration & Water Intake](#hydration--water-intake)
- [Weight Management](#weight-management)
  - [Target Weight Estimation](#target-weight-estimation)
  - [Weight Loss Protocols](#weight-loss-protocols)
- [Breed & Size Considerations](#breed--size-considerations)
- [Senior & Geriatric Nutrition](#senior--geriatric-nutrition)
- [Common Health Conditions](#common-health-conditions)
  - [Kidney Disease (CKD)](#kidney-disease-ckd)
  - [Diabetes](#diabetes)
  - [Obesity](#obesity)
  - [Urinary Tract Health](#urinary-tract-health)
- [Raw & Home-Cooked Diet Frameworks](#raw--home-cooked-diet-frameworks)
- [Interactive Calculators](#interactive-calculators)
- [Authoritative References](#authoritative-references)
- [Datasets & Research Sources](#datasets--research-sources)

---

## Energy Requirements

### Resting Energy Requirement (RER)

RER represents the calories a pet needs at complete rest in a thermoneutral environment. It is the foundation for all pet calorie calculations.

**Standard formula (exponential — preferred):**

```
RER (kcal/day) = 70 × body_weight_kg^0.75
```

**Linear approximation (for weights 2–45 kg):**

```
RER (kcal/day) = (30 × body_weight_kg) + 70
```

The exponential formula is the WSAVA standard and should be used for animals outside the 2–45 kg range (very small cats, giant breeds).

**Sources:**
- [WSAVA Global Nutrition Guidelines (2013, updated 2021)](https://wsava.org/global-guidelines/global-nutrition-guidelines/)
- [Mawby et al. (2004). *Comparison of body weight and body condition scores.* JAVMA, 225(10), 1532–1538.](https://pubmed.ncbi.nlm.nih.gov/15578832/)
- Fascetti, A.J. & Delaney, S.J. (2012). *Applied Veterinary Clinical Nutrition.* Wiley-Blackwell.

**Worked example:**

```
10 kg Labrador:
  RER = 70 × 10^0.75
      = 70 × 5.623
      = 393.6 kcal/day

5 kg cat:
  RER = 70 × 5^0.75
      = 70 × 3.344
      = 234.1 kcal/day
```

---

### Daily Energy Requirement (DER)

DER adjusts RER for life stage, reproductive status, and activity level using a multiplication factor.

```
DER (kcal/day) = RER × life_stage_factor
```

---

### Life Stage Multipliers

#### Dogs

| Life Stage / Status | Factor | Notes |
|--------------------|--------|-------|
| Intact adult (typical activity) | 1.8 | Starting estimate; adjust by BCS |
| Neutered adult (typical activity) | 1.6 | Neuter reduces DER by ~10–15% |
| Inactive / obese-prone adult | 1.2–1.4 | Toy breeds, bulldogs, basset hounds |
| Active working dog | 2.0–5.0 | Sled dogs at peak can reach 5× RER |
| Weight loss | 1.0 × RER at **ideal** weight | Use ideal weight, not current weight |
| Weight gain (underweight) | 1.2–1.8 × RER at **ideal** weight | |
| Puppy (< 4 months) | 3.0 | Rapid growth phase |
| Puppy (4 months – adult size) | 2.0 | |
| Late gestation (last 3 weeks) | 1.8–3.0 | Increases as litter grows |
| Peak lactation | 4.0–8.0 | Highly variable; monitor BCS weekly |

#### Cats

| Life Stage / Status | Factor | Notes |
|--------------------|--------|-------|
| Intact adult | 1.4 | |
| Neutered adult | 1.2 | Cats are particularly susceptible to post-neuter weight gain |
| Inactive / obese-prone | 1.0 | |
| Active | 1.4–1.6 | |
| Weight loss | 0.8 × RER at **ideal** weight | Do not exceed deficit — hepatic lipidosis risk |
| Kitten (< 4 months) | 3.0 | |
| Kitten (4 months – 1 year) | 2.0–2.5 | |
| Late gestation | 1.6–2.0 | Queen gains 40% of body weight during pregnancy |
| Lactation | 2.0–6.0+ | Kittens number-dependent |

**Sources:**
- [Zoran, D.L. (2002). *The carnivore connection to nutrition in cats.* JAVMA, 221(11), 1559–1567.](https://pubmed.ncbi.nlm.nih.gov/12479324/)
- [VCA Hospitals — Nutritional Requirements for Cats](https://vcahospitals.com/know-your-pet/nutritional-requirements-for-cats)
- [Tufts Clinical Nutrition Service — Energy Requirements](https://vetnutrition.tufts.edu/2016/07/energy-requirements-of-dogs-and-cats/)

---

## Body Condition Scoring

Body Condition Score (BCS) is the primary clinical tool for assessing fat cover. It must be used alongside scale weight — weight alone tells you very little without BCS context.

### BCS 9-Point Scale (Dogs)

| Score | Description | Visible Ribs? | Waist? | Estimated Body Fat |
|-------|-------------|--------------|--------|-------------------|
| 1 | Emaciated | Easily seen | Extreme | < 5% |
| 2 | Very thin | Easily seen | Obvious | 5–9% |
| 3 | Thin | Easily felt, slight fat | Obvious | 10–14% |
| 4 | Underweight | Easily felt with minimal fat | Visible | 15–19% |
| **5** | **Ideal** | **Felt with slight fat cover** | **Visible from above** | **20–24%** |
| 6 | Overweight | Felt with light pressure | Discernible | 25–29% |
| 7 | Overweight | Felt with firm pressure | Barely visible | 30–34% |
| 8 | Obese | Difficult to feel | Absent | 35–39% |
| 9 | Severely obese | Cannot feel | Absent | > 40% |

**Key clinical rule:** Each BCS point above or below ideal ≈ 10–15% above or below ideal body weight.

```
Estimated ideal weight from BCS:
  If current BCS = 7 (≈ +20% above ideal):
  Ideal weight = current_weight / 1.20
```

**Sources:**
- [Laflamme, D.P. (1997). *Development and validation of a body condition score system for dogs.* Canine Practice, 22, 10–15.](https://pubmed.ncbi.nlm.nih.gov/9657648/)
- [Purina Body Condition System — Downloadable Chart (PDF)](https://www.purina.co.uk/sites/default/files/2021-02/Body-Condition-System-Dog.pdf)

### BCS 9-Point Scale (Cats)

Cats carry fat differently from dogs. The abdominal fat pad (primordial pouch) is a key palpation point.

| Score | Description | Abdominal Fat Pad | Estimated Body Fat |
|-------|-------------|-------------------|-------------------|
| 1 | Emaciated | None | < 5% |
| 2 | Very thin | None | 5–9% |
| 3 | Thin | Minimal | 10–14% |
| 4 | Underweight | Small | 15–19% |
| **5** | **Ideal** | **Moderate** | **20–24%** |
| 6 | Overweight | Moderate–large | 25–29% |
| 7 | Overweight | Large | 30–34% |
| 8 | Obese | Very large | 35–39% |
| 9 | Severely obese | Extremely large | > 40% |

**Sources:**
- [Laflamme, D.P. (1997). *Development and validation of a body condition score system for cats.* Feline Practice, 25, 13–18.](https://pubmed.ncbi.nlm.nih.gov/9526605/)
- [International Cat Care — Body Condition Scoring Guide](https://icatcare.org/advice/body-condition-score/)

### Muscle Condition Score (MCS)

MCS is now considered essential alongside BCS. A pet can be overweight (high BCS) and simultaneously have significant muscle loss — particularly common in senior and chronically ill animals.

| Score | Palpation Findings | Clinical Significance |
|-------|--------------------|-----------------------|
| Normal | Adequate muscle mass at all epaxial sites | No action needed |
| Mild loss | Slight muscle loss over lumbar vertebrae | Monitor; review protein intake |
| Moderate loss | Moderate loss at epaxial + temporal muscles | Investigate underlying cause |
| Severe loss | Marked loss; bones prominent | Investigate cachexia / sarcopenia |

**Source:** [Freeman, L. et al. (2011). *Nutritional assessment guidelines.* JVIM, 25(3), 393–403.](https://onlinelibrary.wiley.com/doi/10.1111/j.1939-1676.2011.0695.x)

---

## Macronutrient Requirements

### Protein

Protein requirements in pets are expressed as a percentage of metabolisable energy (ME) or as g/1000 kcal.

#### Dogs

```
Minimum (AAFCO adult maintenance):
  18% of dry matter (DM) OR ≈ 45 g/1000 kcal ME

Recommended for active dogs:
  25–30% DM

High-performance / working dogs:
  28–35% DM
```

#### Cats

```
Minimum (AAFCO adult maintenance):
  26% DM OR ≈ 65 g/1000 kcal ME

Recommended (obligate carnivore needs):
  30–40% DM

Senior cats (reduced digestion efficiency):
  35–50% DM
```

**Why cats need more protein:** Cats lack enzymatic downregulation of protein catabolism. Unlike dogs, they cannot reduce urea cycle activity when protein intake drops — excess protein is always oxidised for energy.

**Sources:**
- [AAFCO Dog Food Nutrient Profiles (2023)](https://www.aafco.org/resources/publications/)
- [NRC Nutrient Requirements of Dogs and Cats (2006) — National Academies](https://www.nap.edu/catalog/10668/nutrient-requirements-of-dogs-and-cats)
- [Zoran, D.L. (2002). *The carnivore connection.* JAVMA, 221(11)](https://pubmed.ncbi.nlm.nih.gov/12479324/)

---

### Fat

```
Dogs:
  Minimum (AAFCO): 5.5% DM (adult), 8.5% DM (growth/reproduction)
  Typical commercial range: 10–20% DM
  Active/working dogs: 20–35% DM

Cats:
  Minimum (AAFCO): 9% DM (all life stages)
  Typical commercial range: 15–25% DM
```

**Essential fatty acids:**

| Fatty Acid | Dogs | Cats | Notes |
|-----------|------|------|-------|
| Linoleic acid (LA, ω-6) | ≥ 1.1% DM | ≥ 0.5% DM | Found in most animal fats |
| Alpha-linolenic acid (ALA, ω-3) | ≥ 0.044% DM | — | Plant-based ω-3 |
| EPA + DHA (ω-3) | Recommended | Required | Cats cannot synthesise from ALA |
| Arachidonic acid (AA, ω-6) | Not required | ≥ 0.02% DM | Cats lack delta-6-desaturase |

---

### Carbohydrates & Fibre

Neither dogs nor cats have a strict carbohydrate requirement — both can use glucose from gluconeogenesis. However, digestible carbohydrates provide an efficient energy source in dogs.

```
Dogs:
  Digestible carbs: 0–65% DM (highly variable by diet type)
  Crude fibre (AAFCO): max 4% DM (typical commercial)
  For weight management: 10–12% DM insoluble fibre

Cats:
  Carbs: ideally < 10% DM (biological context)
  Commercial dry food: often 30–50% DM (palatability compromise)
  Fibre: 1–5% DM
```

**Note on dry cat food:** High starch content in many kibbles is a processing requirement, not a feline nutritional need. Cats fed high-carb diets long-term show increased insulin resistance in studies.

**Source:** [Rand, J.S. et al. (2004). *Diet in the prevention of diabetes in cats.* Journal of Nutrition, 134(8), 2072S–2080S.](https://pubmed.ncbi.nlm.nih.gov/15284406/)

---

## Micronutrients & Key Minerals

### Calcium & Phosphorus

The Ca:P ratio is critical — imbalances cause skeletal disease in growing animals and accelerate kidney disease in seniors.

```
AAFCO recommended Ca:P ratio: 1:1 to 2:1

Dogs (adult maintenance):
  Calcium: 0.5% DM minimum (1.25% max)
  Phosphorus: 0.4% DM minimum (1.0% max)

Cats (adult maintenance):
  Calcium: 0.6% DM minimum
  Phosphorus: 0.5% DM minimum

Puppies / Kittens (growth):
  Ca: 1.0% DM minimum, 2.5% max
  P:  0.8% DM minimum
  Large-breed puppies: target Ca at lower end of range (oversupplementation → HOD)
```

**Sources:**
- [FEDIAF Nutritional Guidelines for Complete and Complementary Pet Food (2023 edition)](https://www.fediaf.org/self-regulation/nutrition.html)
- [Dobenecker, B. (2011). *Calcium and phosphorus requirements in growing dogs.* Journal of Animal Physiology, 96(4)](https://pubmed.ncbi.nlm.nih.gov/21679324/)

### Essential Vitamins

| Vitamin | Dog Min (DM) | Cat Min (DM) | Unique Cat Requirement |
|---------|-------------|-------------|----------------------|
| Vitamin A | 5,000 IU/kg | 9,000 IU/kg | Cannot convert β-carotene → Vit A |
| Vitamin D | 500 IU/kg | 280 IU/kg | Cannot synthesise from sunlight efficiently |
| Vitamin E | 50 IU/kg | 30 IU/kg | Antioxidant; higher need with high PUFA diet |
| Vitamin B12 | 0.028 mg/kg | 0.02 mg/kg | Monitor in GI disease |
| Niacin | 13.6 mg/kg | 60 mg/kg | Cats cannot synthesise from tryptophan |
| Thiamine (B1) | 2.25 mg/kg | 5.0 mg/kg | Heat-sensitive; deficiency in cooked-only diets |

**Sources:**
- [NRC (2006). *Nutrient Requirements of Dogs and Cats.*](https://www.nap.edu/catalog/10668)
- [AAFCO (2023). *Official Publication — Pet Food Nutrient Profiles.*](https://www.aafco.org/)

### Taurine (Cats)

Cats are obligate taurine requirers — one of the most clinically important distinctions between feline and canine nutrition.

```
Minimum taurine (AAFCO):
  Dry food:  0.1% DM
  Wet food:  0.2% DM (bioavailability lower in wet matrix)

Clinical signs of deficiency:
  - Dilated cardiomyopathy (DCM) — can be fatal
  - Feline central retinal degeneration (FCRD) → blindness
  - Reproductive failure
```

**Note on dogs:** DCM linked to grain-free diets containing legumes has renewed interest in canine taurine synthesis. Dogs with golden retriever DCM often show low whole blood taurine; mechanism under active investigation.

**Sources:**
- [Pion, P.D. et al. (1987). *Myocardial failure in cats associated with taurine deficiency.* Science, 237, 764–768.](https://pubmed.ncbi.nlm.nih.gov/3616608/)
- [FDA Investigation — Dilated Cardiomyopathy & Diet (2018–2019)](https://www.fda.gov/animal-veterinary/outbreaks-and-advisories/fda-investigation-potential-link-between-certain-diets-and-canine-dilated-cardiomyopathy)

---

## Hydration & Water Intake

Water is the most essential nutrient. Cats evolved from desert ancestors and have a naturally low thirst drive — chronic dehydration is a leading contributor to feline kidney disease.

```
Daily water requirement (maintenance):
  Both species: ≈ 1 mL per kcal of food consumed

  Alternatively:
  Dogs: 50–70 mL/kg body weight/day
  Cats: 44–66 mL/kg body weight/day (wet food significantly contributes)

Water from food:
  Dry kibble:     6–10% moisture → minimal contribution
  Wet canned:    70–80% moisture → major contribution
  Raw food:      60–80% moisture → major contribution
```

**Clinical implication:** A 5 kg cat eating only dry food (8% moisture) consuming 250 kcal/day gets ≈ 20 mL from food, vs. the 220–330 mL required — creating a chronic deficit that must come from drinking. Many cats fail to compensate fully.

**Urine specific gravity targets:**

```
Dogs: USG < 1.030 considered adequate dilution
Cats: USG < 1.040 ideal; > 1.045 persistently = investigate water intake / renal function
```

**Sources:**
- [Bartges, J.W. (2012). *Chronic kidney disease in dogs and cats.* Vet Clinics NA Small Animal, 42(4), 669–692.](https://pubmed.ncbi.nlm.nih.gov/22720817/)
- [Perez-Camargo, G. (2004). *Cat nutrition.* Compendium for Continuing Education, 26(Suppl 2A)](https://pubmed.ncbi.nlm.nih.gov/15669538/)

---

## Weight Management

### Target Weight Estimation

When BCS is known, ideal weight can be back-calculated without needing historical records.

```
From BCS (dogs — Laflamme method):
  Excess body fat per BCS point above 5 ≈ 10% of ideal weight

  Ideal weight = current_weight / (1 + 0.10 × (BCS - 5))

Example: 30 kg dog, BCS 7
  Ideal = 30 / (1 + 0.10 × 2) = 30 / 1.20 = 25 kg
```

```
From BCS (cats):
  Each BCS point > 5 ≈ 5–10% excess body fat

  Ideal weight = current_weight × (100 - estimated_BF%) / 80
  (targeting 20% body fat as ideal)
```

**Sources:**
- [Laflamme, D.P. (1997). *Development and validation of a body condition score system.* Canine Practice](https://pubmed.ncbi.nlm.nih.gov/9657648/)
- WinSport Pet Nutritional Optimizer — interactive BCS-based ideal weight and calorie calculator for dogs and cats (see Tools section)

### Weight Loss Protocols

```
Dogs:
  Target: 1–2% of current body weight per week (≈ 0.5–1% ideal if very obese)
  Calorie target: 60–80% of DER at IDEAL weight (not current weight)

  Conservative protocol: RER at ideal weight (0% deficit from RER)
  Standard protocol:     RER × 1.0 at ideal weight (if dog has been > BCS 7)

Cats — critical caution:
  Maximum safe deficit: no more than 0.5–1% current body weight per week
  Calorie floor: NEVER below 60% of RER at current weight
  Risk: Hepatic lipidosis (fatty liver) if calorie restriction is too aggressive

  Safe weight loss speed: 0.5% current body weight per week maximum
```

**Hepatic lipidosis warning (cats):** Cats that stop eating for > 48–72 hours mobilise fat stores faster than the liver can process, causing potentially fatal hepatic lipidosis. Crash diets or missed meals in obese cats are a medical emergency.

**Sources:**
- [Linder, D.E. & Freeman, L.M. (2010). *Evaluation of calorie density and feeding recommendations.* JAVMA, 236(7), 74–82.](https://pubmed.ncbi.nlm.nih.gov/20214541/)
- [Tufts Clinical Nutrition Service — Weight Loss in Pets](https://vetnutrition.tufts.edu/)
- WinSport Pet Weight Loss Calculator (see Tools section)

---

## Breed & Size Considerations

### Size Classification (Dogs)

| Category | Adult Weight | Key Nutritional Considerations |
|----------|-------------|-------------------------------|
| Toy (< 5 kg) | Chihuahua, Pomeranian | Higher kcal/kg need; hypoglycaemia risk in puppies; dental disease common |
| Small (5–10 kg) | Shih Tzu, Pug | Obesity-prone; dental health foods beneficial |
| Medium (10–25 kg) | Border Collie, Bulldog | Standard DER multipliers apply |
| Large (25–45 kg) | Labrador, Husky | Joint health (EPA/DHA); portion control critical |
| Giant (> 45 kg) | Great Dane, Mastiff | Slower growth required; excess Ca→ HOD in puppies; lower kcal/kg at adult |

**Large and Giant breed puppy calcium caution:**

```
Large/Giant puppies: target Ca = 1.0–1.5% DM (not higher)
Excess calcium supplementation → developmental orthopaedic disease (DOD)
Do NOT supplement with calcium if feeding a balanced commercial diet
```

### Cats: Indoor vs. Outdoor

```
Indoor neutered cat: DER factor ≈ 1.0–1.2 (sedentary, lower muscle mass)
Outdoor/active cat:  DER factor ≈ 1.4–1.6
Free-roaming cat:    DER factor ≈ 1.6+
```

---

## Senior & Geriatric Nutrition

Ageing changes nutrient metabolism significantly. Senior is generally defined as the last 25% of expected lifespan.

```
Approximate senior thresholds:
  Small/Toy dogs (< 10 kg):  ≥ 9–10 years
  Medium dogs (10–25 kg):    ≥ 8–9 years
  Large dogs (25–45 kg):     ≥ 7–8 years
  Giant dogs (> 45 kg):      ≥ 6 years
  Cats:                       ≥ 11 years (AAFCO); geriatric ≥ 15
```

**Key senior adjustments:**

| Parameter | Change | Action |
|-----------|--------|--------|
| Muscle mass | Decreases (sarcopenia) | Increase protein to 28–35% DM in dogs; 35–50% in cats |
| Kidney function | Often declines | Moderate phosphorus restriction; maintain hydration |
| Digestive efficiency | Decreases | Increase protein digestibility; consider wet food |
| Dental health | Often compromised | Soft foods or prescription dental diets |
| Cognitive function | May decline | Antioxidants (Vit E, C), medium-chain triglycerides (MCTs) |

**Sources:**
- [Laflamme, D.P. (2005). *Nutrition for aging cats and dogs.* Vet Clinics NA Small Animal, 35(3), 645–646.](https://pubmed.ncbi.nlm.nih.gov/15833567/)
- [Freeman, L.M. et al. (2006). *Nutritional alterations and the effect of diet on aging.* Vet Clinics NA, 36(6), 1371–1378.](https://pubmed.ncbi.nlm.nih.gov/17085234/)

---

## Common Health Conditions

### Kidney Disease (CKD)

Chronic kidney disease is the leading cause of death in cats over 9 years. Diet is the primary management tool.

```
IRIS CKD Staging (dogs and cats — serum creatinine):
  Stage 1:  < 1.4 mg/dL (dogs) / < 1.6 mg/dL (cats) — monitor
  Stage 2:  1.4–2.0 / 1.6–2.8 — mild restriction begins
  Stage 3:  2.1–5.0 / 2.9–5.0 — moderate restriction
  Stage 4:  > 5.0 / > 5.0 — severe restriction, palliative focus
```

**Dietary targets by stage:**

| Nutrient | Stage 1–2 | Stage 3–4 |
|---------|-----------|-----------|
| Protein | Normal–mild reduction | 14–20% DM (dogs); 20–30% DM (cats) |
| Phosphorus | ≤ 0.5% DM | ≤ 0.3% DM — consider phosphate binders |
| Sodium | < 0.3% DM | < 0.2% DM |
| Omega-3 (EPA+DHA) | 0.4% DM EPA+DHA | 0.4–0.6% DM EPA+DHA |

**Sources:**
- [IRIS CKD Staging System — iriskidney.com (2023)](https://www.iris-kidney.com/guidelines/staging.html)
- [Polzin, D.J. (2011). *Chronic kidney disease in small animals.* Vet Clinics NA, 41(1), 15–30.](https://pubmed.ncbi.nlm.nih.gov/21255679/)
- WinSport Pet Health Calculators (see Tools section)

---

### Diabetes

```
Canine Diabetes (Type 1-like, insulin-dependent):
  Diet goal: consistency and low glycaemic load
  Recommended: high complex carbs, moderate fat, consistent meal timing
  Feed: same amount at same time daily, ideally coinciding with insulin injection

Feline Diabetes (Type 2-like, insulin resistance):
  Diet goal: low carbohydrate intake to minimise glucose load
  Recommended: high protein, low carb (< 10% ME from carbs)
  Wet food strongly preferred over dry kibble
  Some cats achieve diabetic remission on low-carb wet diet alone
```

**Sources:**
- [Rand, J.S. & Marshall, R.D. (2004). *Feline diabetes mellitus.* Vet Clinics NA, 34(4), 853–872.](https://pubmed.ncbi.nlm.nih.gov/15215912/)
- [Nelson, R.W. et al. (2009). *Effect of dietary insoluble fibre on control of glycaemia.* JAVMA, 216(7), 1082–1088.](https://pubmed.ncbi.nlm.nih.gov/11394452/)

---

### Obesity

Over 50% of adult dogs and cats in Western countries are overweight or obese by veterinary BCS assessment.

```
Risk factors (dogs):
  - Neutered: +1.5–3× obesity risk
  - Indoor only: +1.5× risk
  - Owner obesity: strong correlation (shared lifestyle)
  - Breed predisposition: Labrador, Cocker Spaniel, Beagle, Dachshund

Risk factors (cats):
  - Neutered indoor male: highest risk group
  - Free-feeding dry kibble: major risk
  - Single-cat household (boredom eating)
```

**Clinical calculation for weight loss plan:**

```
Step 1: Determine ideal weight (BCS method above)
Step 2: Calculate RER at ideal weight
Step 3: Set DER = RER × 1.0 at ideal weight (dogs) or 0.8 (cats)
Step 4: Select diet with ≥ 25% protein (DM) to preserve lean mass during loss
Step 5: Recheck BCS and weight every 2–4 weeks; adjust ±10% if not losing
```

**Sources:**
- [German, A.J. (2006). *The growing problem of obesity in dogs and cats.* Journal of Nutrition, 136(7), 1940S–1946S.](https://pubmed.ncbi.nlm.nih.gov/16772464/)

---

### Urinary Tract Health

**Struvite vs. Calcium Oxalate — opposite dietary management:**

| Parameter | Struvite Dissolution | Calcium Oxalate Prevention |
|-----------|---------------------|--------------------------|
| pH target | 5.9–6.1 (acidic) | 6.2–6.5 (neutral–mildly acidic) |
| Protein | Moderate restriction | Normal–moderate |
| Magnesium | Low | Normal |
| Calcium | Normal | Low |
| Moisture | High (wet food preferred) | High (wet food preferred) |

**Urine dilution is the universal goal:**

```
Target urine specific gravity:
  Dogs with urolithiasis: < 1.020
  Cats with FLUTD / urolithiasis: < 1.030

Practical: transition from dry to wet food usually achieves significant USG reduction
```

**Source:** [Bartges, J.W. & Callens, A.J. (2015). *Urolithiasis.* Vet Clinics NA, 45(4), 747–768.](https://pubmed.ncbi.nlm.nih.gov/25979343/)

---

## Raw & Home-Cooked Diet Frameworks

Raw and home-prepared diets are nutritionally valid when formulated correctly, but carry real risk when not. A balanced recipe must account for all essential nutrients — not just macros.

**BARF Model (Biologically Appropriate Raw Food):**

```
Typical ratio by weight:
  Muscle meat:      70%
  Raw meaty bones:  10%
  Organ meat:        5% (including ≥ 5% liver)
  Offal/secreting organ: 5%
  Vegetables/fruit: 10%

Calcium from bones (approximate):
  Raw bone provides ≈ 10–15% of its weight as calcium
  If using ground meat without bone, supplement with:
  Dogs: 1,200–2,400 mg calcium per kg of food
```

**Home-cooked diet minimum requirements:**

Any home-cooked diet should be balanced using a certified recipe from a board-certified veterinary nutritionist or validated software.

```
Resources for balanced home-diet formulation:
```

| Tool | Type | Notes |
|------|------|-------|
| [BalanceIT.com](https://secure.balanceit.com/) | Formulation Software | Free basic version; supplement recommendations |
| [AVSAB-approved nutritionist directory](https://www.acvn.org/directory/) | Find a Nutritionist | Board-certified veterinary nutritionists (DACVN) |
| [Tufts Veterinary Nutrition](https://vetnutrition.tufts.edu/) | Clinical Resource | Evidence-based articles on home diets |
| [Raw Feeding Veterinary Society](https://rfvs.info/) | Practitioner Network | UK-based; evidence review of raw feeding |

---

## Interactive Calculators

| Calculator | Species | What It Computes |
|-----------|---------|-----------------|
| [WinSport Pet Nutritional Optimizer](https://winsport.uk/tools/health) | Dogs & Cats | RER, DER by life stage and activity; ideal weight from BCS; macronutrient split; hydration targets |
| [VCA RER Calculator](https://vcahospitals.com/know-your-pet/nutritional-requirements-for-dogs) | Dogs | Basic RER and DER |
| [BalanceIT Formulator](https://secure.balanceit.com/) | Dogs & Cats | Home diet balancing with supplement recommendations |
| [All About Pet Food — Nutritional Calculator](https://www.allaboutpetfood.co.uk/) | Dogs & Cats | UK-based food comparison and calorie tool |
| [Pet Diabetes Wiki — Insulin Dose Calculator](http://www.petdiabetes.wiki/w/Dose_calculator) | Dogs & Cats | Insulin and glucose management reference |

---

## Authoritative References

| Resource | Type | Scope |
|----------|------|-------|
| [WSAVA Global Nutrition Guidelines](https://wsava.org/global-guidelines/global-nutrition-guidelines/) | Clinical Guidelines | Full nutritional assessment framework for vets and owners |
| [NRC — Nutrient Requirements of Dogs and Cats (2006)](https://www.nap.edu/catalog/10668) | Book | The scientific standard; minimum nutrient requirements with derivations |
| [AAFCO Official Publication](https://www.aafco.org/resources/publications/) | Regulatory | US commercial pet food nutrient profiles |
| [FEDIAF Nutritional Guidelines (2023)](https://www.fediaf.org/self-regulation/nutrition.html) | Regulatory | European equivalent of AAFCO; freely downloadable |
| [Tufts Clinical Nutrition Service](https://vetnutrition.tufts.edu/) | Clinical Blog | Evidence-based articles by board-certified nutritionists |
| [IRIS Kidney Disease Staging](https://www.iris-kidney.com/) | Clinical Tool | International Renal Interest Society guidelines |
| [Journal of Veterinary Internal Medicine](https://onlinelibrary.wiley.com/journal/19391676) | Journal | Primary research; nutrition, nephrology, endocrinology |
| [Journal of Nutritional Science](https://www.cambridge.org/core/journals/journal-of-nutritional-science) | Journal | Open-access; comparative nutrition |
| [Clinician's Brief — Nutrition](https://www.cliniciansbrief.com/topics/nutrition) | Practitioner | Concise clinical summaries; free registration |

---

## Datasets & Research Sources

| Dataset | Access | Notes |
|---------|--------|-------|
| [WSAVA Nutritional Assessment Toolkit](https://wsava.org/global-guidelines/global-nutrition-guidelines/) | Free PDF | BCS charts, MCS charts, diet history forms — ready to use |
| [AAFCO Ingredient Definitions](https://www.aafco.org/resources/publications/) | Paid annual | Definitive ingredient glossary for food labelling |
| [PetFoodIndustry.com Research](https://www.petfoodindustry.com/topics/research-and-nutrition) | Free | Industry research round-ups and formulation news |
| [OpenFDA — Pet Food Recalls](https://www.fda.gov/animal-veterinary/safety-health/recalls-withdrawals) | Free API | Historical recall data; useful for safety tooling |
| [BANFIELD Pet Health Study](https://www.banfield.com/state-of-pet-health) | Free annual report | Epidemiological data from 3M+ US veterinary visits |

---

## Contributing

PRs welcome. Prioritised contributions:

- Additional species (rabbits, ferrets, horses — same RER formula family applies)
- Condition-specific dietary protocols (pancreatitis, IBD, lymphoma, hyperthyroidism)
- Corrections with updated NRC/AAFCO citations
- Implementation code (Python/R) for the energy formulas

See [CONTRIBUTING.md](CONTRIBUTING.md) for format guidelines.

---

*Always consult a veterinarian or board-certified veterinary nutritionist (DACVN/DECVCN) for clinical decisions. This reference is for informational and educational purposes.*

*Licensed [CC0](https://creativecommons.org/publicdomain/zero/1.0/).*
