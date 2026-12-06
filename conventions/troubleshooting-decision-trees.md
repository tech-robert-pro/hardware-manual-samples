# Troubleshooting Structure — Symptom-First Decision Tables

**What this demonstrates:** how failure-response content is organized
around what the user can observe (symptom), not what the engineer
suspects (cause) — the reorientation that makes a troubleshooting
section usable by someone who doesn't know the technology.

## Structure

Rows are symptom-first and user-observable:

| Symptom (as the user experiences it) | Action to try, in intervention order | Escalate to |
|---|---|---|
| "No image on screen" | sequence of escalating actions: check power indicator → check input source selection → check cable seating | support contact |

## Rules
- Branch on what the user SEES, never on internal cause ("cable
  seating" phrased as the observable action, not "signal failure")
- Actions ordered cheapest-intervention-first (physical check before
  setting change before reset)
- Each row independently actionable — a user landing mid-table gets a
  complete response without reading adjacent rows
- Long-press/hotkey unlock procedures documented as their own rows in a
  keyed-behavior table (which buttons held how long produce which
  lock/unlock), because these are invisible states users get trapped
  in — the table exists so the trapped state is diagnosable from
  symptoms alone
- Care/misuse boundaries cross-referenced: where a wrong intervention
  voids warranty (unauthorized repair, aggressive cleaning), the row
  says so and points at the warranty section
- Feedback-loop rule: every quarter's support-ticket themes get folded
  into the next revision's symptom list — the table is a living index
  of how users actually fail

## Why it's this way
- Symptom-first ordering came from rejecting the engineer-first
  alternative: users can report what they see; they cannot report what
  failed. Meeting them at observation turns every ticket into
  "find my row"
- Escalation column exists because troubleshooting's real endpoint is
  a clean support handoff — the guide defines which attempts qualify
  a user for escalation, which makes support intake faster
