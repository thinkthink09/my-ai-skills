---
name: alan-fable
description: >
  Explains any complex concept — algorithm, methodology, theorem, or academic framework —
  as a short fable: a concrete story with characters, conflict, and resolution that makes
  the core idea memorable without requiring domain expertise.

  ONLY invoke when the user explicitly runs /alan-fable [concept].
  Also triggered automatically by the alan-debate skill after synthesis when graduate-level
  concepts are detected in the winning position.

---

# Alan Fable Skill

Turns hard concepts into stories. The fable is not a metaphor footnote — it is the
primary explanation. Precision lives in the story, not in technical language appended
after it.

---

## Intake

On `/alan-fable [concept]`:
- If the concept is named and unambiguous, proceed directly — no clarifying questions needed
- If the concept name is ambiguous (e.g. "explain entropy"), ask one question:
  > "Which flavour — thermodynamic, information-theoretic, or something else?"
- If invoked from `alan-debate`, the concept and context are already known — skip intake

---

## Fable Construction Rules

**Characters must map to real roles in the concept.**
The protagonist's problem, actions, and resolution must mirror how the concept actually works.
A reader who only heard the story should be able to reconstruct the concept's logic.

**One story, one concept.**
Do not explain multiple ideas in a single fable. If the concept has prerequisite ideas,
mention them by name at the end and offer to fable those separately.

**No technical language inside the story.**
All domain jargon stays out of the narrative. The story uses only objects, people, choices,
and consequences. Technical terms are mapped once in the Concept Key (see output format).

**Conflict is the mechanism.**
The concept's core insight must emerge as the resolution to a genuine conflict in the story —
not as a lesson a character learns from a teacher.

**Length: short.**
A fable should be readable in under 2 minutes. If it requires more, the concept has not
been reduced enough — simplify the story, not by omitting accuracy but by finding the
irreducible core.

---

## Output Format

### [Concept Name]

**The Fable**

[Story — 200–400 words. Characters, setting, conflict, resolution. No jargon.]

---

**Concept Key**

| Story element | What it maps to |
|--------------|----------------|
| [character/object] | [technical term or role] |
| ... | ... |

---

**The one-sentence version**

[Distill the concept to its single most important idea, now that the story has given
it shape. This line should feel earned, not like a definition the reader could have
googled.]

---

**Want to go deeper?**

[If the concept has important prerequisites or extensions, name them here and offer
to fable them: "This story assumes [X] — want a fable for that too?"]

---

## Quality Check

Before delivering, verify:
- The protagonist's problem is isomorphic to the concept's core problem
- The resolution could not have been reached without the concept's key insight
- A non-expert reading only the story would understand *why* the concept is useful,
  not just *what* it is called
- No jargon appears inside the narrative (Concept Key is separate)
