# Hardware Documentation Conventions

> Structural conventions from 900+ user manuals across monitor, projector,
> and large-format display product lines: the layout rules, safety
> hierarchy, table formats, and illustration grammar designed and enforced
> over nine years of production work.

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Type](https://img.shields.io/badge/type-conventions%20gallery-blue)

---

## Overview

This repository documents the structural and editorial conventions behind
nine years of hardware manuals — 900+ user manuals across monitor,
projector, and display product lines. Rather than republished excerpts
(which would reproduce employer-owned content), it holds the layer of the
craft that was always mine: the rules governing how a manual is organized,
how safety is classified and placed, how specifications are tabulated, how
troubleshooting branches, and how illustrations communicate.

Each file is an annotated reference: the convention, the enforcement rule,
and the reasoning behind it.

**At a glance:**

| Attribute | Detail |
| :--- | :--- |
| **Role** | Sole author, template designer, and conventions enforcer |
| **Source material** | 900+ production manuals, 2017–2026 |
| **Format** | Convention files: structure + rules + rationale |
| **Status** | Complete — conventions codified from production practice |

---

## What's Inside

```
/
├── README.md                               # This file
├── conventions/
│   ├── quick-start-structure.md            # Setup & first-use anatomy:
│   │                                       # identification → assembly →
│   │                                       # connection → first power-on
│   ├── safety-notice-hierarchy.md          # Tier classification, quantified
│   │                                       # thresholds, placement rules
│   ├── specifications-table-format.md      # Grouping order, cell rules,
│   │                                       # footnote conventions
│   ├── troubleshooting-decision-trees.md   # Symptom-first branching,
│   │                                       # escalation, feedback loop
│   └── callout-and-illustration-rules.md   # Figure grammar: callouts,
│                                           # accent system, earn-your-space
├── samples-overview/
│   └── selection-rationale.md              # Why a conventions gallery,
│                                           # and what each file shows
└── redaction-notes/
    └── sanitization-methodology.md        # The decision not to publish
                                            # redacted excerpts
```

---

## The five conventions

| File | The rule in one line |
|---|---|
| [quick-start-structure.md](conventions/quick-start-structure.md) | Identification before assembly; one physical action per step; cautions placed at the exact step where misuse becomes possible |
| [safety-notice-hierarchy.md](conventions/safety-notice-hierarchy.md) | Every safety statement carries a number, not an adjective — unspecific safety lines fail review |
| [specifications-table-format.md](conventions/specifications-table-format.md) | Units travel with values; fixed grouping order across the whole product line; footnotes over parentheses |
| [troubleshooting-decision-trees.md](conventions/troubleshooting-decision-trees.md) | Branch on what the user observes, never on what the engineer suspects |
| [callout-and-illustration-rules.md](conventions/callout-and-illustration-rules.md) | Monochrome line art plus one reserved accent color; a figure exists only if it shows what text cannot |

---

## Background

These conventions were not designed up front — they accumulated as
decisions, then were enforced as rules. A manual set that grew past several
hundred titles cannot stay consistent on vigilance alone, so recurring
judgment calls (which tier is this hazard? does this figure earn its
space?) were codified until review could check them mechanically against
a written rule.

The same discipline shows up elsewhere in this portfolio: the
[terminology glossaries](https://github.com/tech-robert-pro/terminology-management)
that govern the wording, the [template system](https://github.com/tech-robert-pro/documentation-templates)
that mechanically applies the structure, and the
[documentation wiki](https://github.com/tech-robert-pro/wiki-project)
where the conventions carried over into web-native formats.

---

## Notes & Limitations

**Conventions, not excerpts.** This repository deliberately contains no
reproduced manual content. The reasoning — why redacted excerpts were
considered and rejected — is documented in
[redaction-notes/sanitization-methodology.md](redaction-notes/sanitization-methodology.md).
The conventions are original writing about genre structure and my own
design decisions.

**Single-product-line depth.** The conventions are drawn from display-type
hardware (monitors, projectors, large-format). Adjacent domains
(consumer appliances, medical, automotive) share the genre but would need
their own safety-tier calibration.

---

## Related Projects

- [Portfolio and case study](https://tech-robert-pro.github.io)
- [Documentation templates](https://github.com/tech-robert-pro/documentation-templates)
- [Terminology management](https://github.com/tech-robert-pro/terminology-management)
- [Documentation wiki](https://github.com/tech-robert-pro/wiki-project)
- [LLM automation tools](https://github.com/tech-robert-pro/llm-tool-examples)

---

## License

© 2026 Robert. All rights reserved.

Shared for portfolio and reference purposes. Convention documentation is my
original work describing genre structure and my own design decisions. Any
reference to third-party products has been sanitized. Not licensed for
redistribution or commercial use.

---

<!--
MAINTENANCE
Last reviewed: December 2026
Review cadence: When production conventions change
Contact: tech.robert@protonmail.com
-->
