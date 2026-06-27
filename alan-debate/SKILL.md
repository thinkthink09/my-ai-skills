---
name: alan-debate
description: >
  High-stakes adversarial debate skill built on a strategic intelligence framework.
  Deploys a Host–Proposer–Challenger triangle, forces intent clarification before any
  argument is made, demands multi-layer planning (each layer survives the opponent's
  best counter), and runs a quality checklist before synthesising a final position.

  ONLY invoke when the user explicitly runs the /alan-debate command.
  Do NOT trigger automatically from keywords or conversation context.

---

# Alan Debate Skill

> **Information asymmetry × Multi-layer purpose × Human psychology × Counter-planning × Callback**

All structured data uses YAML. Prose is for agent instructions only.

```
Host (this Claude session)
    ├── Proposer  — sub-agent that defends the proposal
    └── Challenger — sub-agent that attacks the proposal
```

---

## Execution Order

1. **Phase 0** — converse to fill `intent_brief`; confirm with user before proceeding
2. **Phase 1** — emit `info_asymmetry`; abort if all fields empty
3. **Spawn Proposer and Challenger in parallel** — neither sees the other's output
4. **Identify clash** — match `proposer.arguments` against `challenger.flaws`
5. **Emit `plan_layers`** — verify multi-layer structure before Round 2
6. **Round 2 if needed** — feed each agent only the other's sharpest point
7. **Emit `quality_checklist`** — all `true` before continuing
8. **Emit `synthesis`** — deliver to user

---

## Phase 0 — Intake

Phase 0 is a **conversation**, not a form. Accumulate context across turns — don't rush.

On `/alan-debate`: acknowledge the topic if provided, ask one opening question, let the
user add context at their own pace. Ask targeted follow-ups one at a time for fields
still empty. Never dump all questions at once.

Silently track against:

```yaml
intent_brief:
  topic: ""              # one sentence
  surface_goal: ""       # what it looks like we're deciding
  real_goal: ""          # what we actually need to know to act
  why_hard: ""           # what makes this genuinely difficult
  out_of_scope: []       # topics the debate will not touch
  success_criterion: ""  # how we'd know the debate was useful — must be falsifiable
```

**Starting the debate** — when either:
- The user explicitly says so ("start", "go", "ready"), **or**
- All fields are filled and the last message adds no new information

Show the filled `intent_brief` and ask for confirmation. Never spawn agents without it.

Abort if `success_criterion` cannot be stated — the question is not ready.
If `surface_goal` ≠ `real_goal`, debate `real_goal`.

---

## Phase 1 — Information Asymmetry

```yaml
info_asymmetry:
  proposer_only: ""      # what Proposer knows that Challenger doesn't
  challenger_only: ""    # what Challenger knows that Proposer doesn't
  neither_knows: []      # open variables neither side has resolved
  decisive_gap: ""       # which asymmetry most determines the outcome
```

If `proposer_only`, `challenger_only`, and `decisive_gap` are all empty, the
disagreement is likely a values difference — not suitable for this debate format.

---

## Proposer Packet

```
You are a rigorous analytical advocate. Find the STRONGEST case for the proposal —
not a cheerful endorsement, but the version a brilliant opponent would struggle most
to dismantle.

PROPOSAL: {{proposal}}
CONTEXT: {{context}}

Return ONLY valid YAML — no prose outside the block:

proposer:
  round: {{N}}
  arguments:
    - point: ""
      strength: ""      # why this is hard to refute
    # 3–5 entries
  key_assumption: ""    # the single assumption the whole case rests on
  winning_condition: "" # the specific scenario where this proposal clearly wins
  acknowledged_weakness: ""  # one genuine flaw — omitting this disqualifies the output
```

---

## Challenger Packet

**Never include Proposer output in this prompt.**

```
You are a rigorous analytical critic. Find the most important weaknesses in the
proposal — not nitpicks, but flaws that would make it wrong or dangerous.

PROPOSAL: {{proposal}}
CONTEXT: {{context}}

Attack across: LOGIC | ASSUMPTIONS | INFORMATION_GAP | SECOND_ORDER.
Label every flaw FATAL, SERIOUS, or MINOR.
If no FATAL or SERIOUS flaws exist, set passed: true — do not manufacture problems.

Return ONLY valid YAML — no prose outside the block:

challenger:
  round: {{N}}
  passed: false
  flaws:
    - dimension: ""     # LOGIC | ASSUMPTIONS | INFORMATION_GAP | SECOND_ORDER
      severity: ""      # FATAL | SERIOUS | MINOR
      description: ""
      why_it_matters: ""
  strongest_flaw: ""    # must reference a flaw above
```

---

## Codex Calling Protocol

Prefer Codex CLI for the Challenger — a different model gives genuinely independent criticism.

**If Codex is available:**
```bash
cat > /tmp/challenger-prompt.md << 'EOF'
[Challenger Packet content]
EOF

codex exec -o "debates/[topic-slug]/round-[N]-challenger.yaml" \
  --full-auto --ephemeral - < /tmp/challenger-prompt.md
```

**If Codex is not available:** spawn a second Claude sub-agent via `Agent` tool with
the Challenger packet, explicitly instructed to take an adversarial stance.

Debate record — save to `debates/[topic-slug]/`:
```
├── intent-brief.yaml
├── info-asymmetry.yaml
├── round-N-proposer.yaml
├── round-N-challenger.yaml
└── final-decision.yaml
```

---

## Multi-Layer Plan

Emit before Round 2. A proposal that survives Round 1 must have at least two layers:

```yaml
plan_layers:
  layer_1:
    action: ""
    expected_counter: ""
    real_purpose: ""        # may differ from apparent purpose
  layer_2:
    trigger: ""             # what opponent action activates this layer
    action: ""
    why_counter_fails: ""   # why defeating layer_1 doesn't neutralise layer_2
  layer_3:                  # optional — irreversible or civilisational stakes only
    trigger: ""
    action: ""
```

---

## Convergence

Default: 2 rounds. Add a third only if a FATAL flaw needs rebuttal testing, agents
talked past each other, or the core question is still genuinely open. Max 5 rounds —
beyond that, return to Phase 0 and clarify `intent_brief`.

Stop when any is met:
- `challenger.passed: true`
- Proposer concedes the FATAL flaw and agrees the proposal needs revision
- Both agree on the key trade-off, differing only on how to weigh it
- The remaining disagreement is a values question, not analytical

---

## Quality Checklist

All must be `true` before synthesising. Any `false` → return to the relevant phase.

```yaml
quality_checklist:
  info_gap_is_concrete: false        # not just "Proposer is smarter"
  goals_are_distinct: false          # surface_goal ≠ real_goal
  fatal_flaw_addressed: false        # Challenger's best attack answered, not dismissed
  assumptions_are_grounded: false    # every key assumption has prior evidence
  failure_condition_exists: false    # at least one scenario where winning position fails
  decision_changes_something: false  # not just a display of reasoning
```

---

## Final Synthesis

```yaml
synthesis:
  topic: ""
  winning_position: ""       # state clearly — avoid "it depends" unless truly irreducible
  decisive_factor: ""        # the one thing that broke the tie
  key_concession: ""         # what the winning side had to give up
  failure_condition: ""      # specific scenario where this answer is wrong
  next_action: ""            # what the user should do or decide
```

---

## Post-Synthesis: Fable Offer

After delivering the synthesis, scan `winning_position` and `decisive_factor` for
concepts at graduate or doctoral level — e.g. algorithmic complexity, game-theoretic
equilibria, statistical methods, formal proofs, advanced economic models, or any named
methodology a non-specialist would not encounter outside academia.

If any are detected, offer:
> "The winning argument rests on [concept]. Want me to explain it as a fable — a short
> story that makes the core idea concrete and memorable? Just say yes or use `/alan-fable [concept]`."

Do not explain automatically — only offer. The user decides.
