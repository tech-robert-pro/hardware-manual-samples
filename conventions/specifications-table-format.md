# Specification Table Format — Rules and Rationale

**What this demonstrates:** how technical data is grouped, normalized,
and footnoted so a spec table serves engineers, buyers, and translators
from the same single layout.

## Grouping order (fixed, across product lines)

1. Panel/display (size, type, native resolution, refresh)
2. Inputs (each interface with its version)
3. Audio (configuration, power output)
4. Power (supply range, typical draw, standby/off ceilings)
5. Physical (weights with/without stand; operating windows)
6. Environmental (temperature range, humidity range)
7. Ergonomic ranges (adjustment extents) — cross-referenced to the
   setup chapter rather than duplicated

## Cell-level rules
- Unit travels with the value in the cell ("35 W", never "35" under a
  "Power" header alone) — tables get split apart in reuse; the cell must
  survive alone
- Tolerances expressed where spec'd (±5%), ranges with en-dashes
- Conditional values footnoted, never parenthesized — parentheses inside
  cells break row scanning and translation segmentation
- Booleans normalized ("Yes"/"No", never ✓/— mixed with text)
- Standby/off power split into separate rows — conflating them hides
  the compliance-relevant number
- No marketing comparatives anywhere in the table; superlatives live
  in marketing, spec tables stay auditable

## Why it's this way
- Fixed grouping order lets reviewers find any spec in seconds across a
  whole product line — the position of "Operating temperature" is the
  same in every manual, which also makes the line-by-line QA pass fast
- Footnote-over-parenthesis came from translation QA: parenthetical
  ambiguities generated translator queries; footnotes parse cleanly
- En-dash ranges are glossary-enforced (see terminology-management) —
  hyphen-vs-dash drift was one of the most frequent validator flags
