# Changelog

## [1.0.0] — 2026-04-01

### Added
- Energy requirements: RER formula (70 × BWkg^0.75), DER with life stage multipliers (puppy 3.0×, adult 1.8×, senior 1.4×)
- Body Condition Scoring: 9-point BCS scale for dogs and cats with visual descriptor table; ideal weight estimation from BCS
- Muscle Condition Score (MCS): 4-level scoring system (normal / mild / moderate / severe wasting) per WSAVA guidelines
- Macronutrient requirements: protein minimums by life stage (AAFCO 2023), fat requirements, carbohydrate and fibre targets
- Micronutrients: calcium:phosphorus ratio guidelines (1:1 to 2:1), essential vitamins table, taurine requirement for cats (DCM risk)
- Hydration: daily water intake formula (ml/day = RER × 1.0), clinical dehydration assessment (skin turgor test)
- Weight management: target weight estimation from BCS, weight loss protocol (0.5–2% body weight per week), DER reduction table
- Breed and size considerations: dog size classification table (toy to giant), indoor vs. outdoor cat energy adjustment
- Senior and geriatric nutrition: age thresholds by breed size, muscle mass maintenance strategies, cognitive support nutrients
- Common health conditions: CKD phosphorus restriction by IRIS stage, diabetic diet low-GI principles, obesity DER reduction, urinary tract pH management
- Python implementations: rer_der_calculator(), bcs_ideal_weight(), weight_loss_plan() functions with worked examples
- Data sources: AAFCO 2023 nutrient profiles, WSAVA nutrition guidelines, IRIS CKD staging system, Laflamme BCS validation study
