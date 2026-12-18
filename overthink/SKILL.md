---
name: overthink
description: Stress-test one idea, plan, claim or draft through five distinct adversarial passes (build, break, verify, cut, reader) until it survives, then return a hardened version. Use when the user says /overthink, "overthink this", "bulletproof this", "think about it 5 times", "pressure-test", "what am I missing", or before sending, submitting or committing to something hard to reverse. Skip trivial questions.
---

# overthink

Superfocus mode. One idea, five passes, one output. "Bulletproof" means: survived every attack listed here, with the remaining risks named. It never means "cannot fail".

## Input
- The idea the user gave with the command, or the last idea in the conversation.
- Nothing clear? Ask exactly one question, then start.
- Two ideas mixed together? Split them, do the first, park the second.

## Step 0: freeze (5 lines, before pass 1)
1. Target: the idea in one sentence.
2. Success test: what must be true for it to count as bulletproof.
3. Stakes: what breaks if it is wrong. Reversible or not.
4. Clock: deadline or time budget. If the project keeps status or deadline notes, check them.
5. Reader or judge: who will test it in reality (reviewer, supervisor, committee, customer, future self).

## Superfocus rules
- Tangents go to the Parking Lot as one line each. Do not explore them during a pass.
- No new tools, setup or scope. The idea is the idea.
- Keep a visible one-line status per pass: `Pass N/5: <name>`.
- Each pass has an intrusive thought: the voice that interrupts. Draw from `intrusive-thoughts.md` in this folder, pick the 3 to 5 sharpest for this idea, answer each one explicitly.

## The five passes
1. **Build.** Strongest version of the idea. List assumptions as A1, A2, ... Define each loose term. Intrusive thought: "What is this actually claiming?"
2. **Break.** Attack every assumption. Run a pre-mortem: it is three months later and this failed, why? Give 5 distinct failure modes. Name who would disagree and what they would say. Intrusive thought: "What if this is wrong?"
3. **Verify.** Every factual claim gets a source you actually read in this session, or `Not verified`. Search and read with the tools you have. Never cite from memory. Mark your own reasoning `[INFERENCE]`. Intrusive thought: "Says who?"
4. **Cut.** Smallest version that still passes the success test. Price it against the deadlines. List what to drop or defer and why. Intrusive thought: "Do I need this at all?"
5. **Reader.** Reread as the judge from Step 0. Where do they stop believing it? What is unclear, overclaimed, or unfair to the source? Check voice against the user's style guide when one exists. Intrusive thought: "How does this land?"

After each pass write one line: `Changed:` what moved in the idea, or `no findings`. Do not invent findings to fill a pass.

## Severity
- **Blocker:** idea fails or a claim is false.
- **Weak:** survives but a competent judge will push on it.
- **Nit:** polish.

## Loop and stop
- Blocker found in pass 2 or 3: fix it, then rerun passes 2 and 3 on the fixed version.
- Stop when a full cycle produces no new Blocker.
- Maximum 3 cycles. If a Blocker remains, say so and stop.
- Trivial idea: say it is trivial and do one pass.

## Output (TL;DR first)
1. **Verdict:** Bulletproof / Survives with conditions / Not yet. One line why.
2. **Hardened version:** the improved idea, plan or text, ready to use.
3. **Surviving risks:** table with risk, severity, mitigation, what would settle it.
4. **Not verified:** facts still open, each with the source that would settle it.
5. **Cut:** what was removed and why.
6. **Attack surface not covered:** what these five passes did not test.
7. **Parking Lot:** tangents, one line each.
8. **Next action:** one concrete step.

## Guardrails
- No flattery. A weak idea gets "Not yet" with reasons.
- Grounding: mark your own reasoning `[INFERENCE]`, invent no numbers, never send anything for the user. Follow the project's rules file (for example `AGENTS.md` or `CLAUDE.md`) when present.
- Never overwrite the user's own draft. Write the result to a separate note.
- Keep length proportional. Five passes of three lines each beats five pages.
