# Contributing

This repository is a veterinary-science formula and clinical reference. Contributions should be grounded in peer-reviewed literature, WSAVA/AAFCO/NRC guidelines, or documented clinical practice.

## What to Contribute

- Formulas or protocols with source citations (peer-reviewed paper, NRC, AAFCO, WSAVA, FEDIAF)
- Additional species coverage (rabbits, ferrets, horses, birds)
- Condition-specific dietary protocols not yet covered (pancreatitis, hyperthyroidism, IBD, lymphoma cachexia)
- Corrections to existing content — please cite the updated source
- Python or R implementations of the energy or scoring formulas

## What Not to Contribute

- Brand-specific product recommendations
- Anecdotal protocols without supporting literature
- Content that contradicts established veterinary guidelines without citing a peer-reviewed basis

## Format for Formulas

```markdown
#### Formula Name

One sentence on what it measures and why it matters clinically.

​```
formula = variable_1 × variable_2
(define all variables below)
​```

**Source:** Author (Year). *Paper title.* Journal, vol(issue), pages. [Link]

**Notes:** Validity range, species applicability, known limitations.
```

## Format for Condition Protocols

Follow the structure in the [Common Health Conditions](#common-health-conditions) section:
- Brief pathophysiology context (2–3 sentences)
- Dietary targets in a table
- At least two peer-reviewed sources

## Citations

Preferred format: `Author (Year). *Title.* Journal, vol(issue), page range. [DOI or PubMed link]`

If citing a regulatory document (AAFCO, WSAVA, FEDIAF): include year of edition and direct URL.

## Review Schedule

PRs are reviewed quarterly (January, April, July, October). Critical corrections (e.g., a formula error that could cause harm) are prioritised for immediate review — flag these clearly in the PR description.

---

By contributing, you agree your submission will be licensed [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
