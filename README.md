# overthink

An agent skill that stress-tests one idea, plan, claim or draft through five adversarial passes, then returns a hardened version.

**Build → Break → Verify → Cut → Reader.** Each pass has its own "intrusive thought" (What is this actually claiming? What if this is wrong? Says who? Do I need this at all? How does this land?). It loops until a full cycle finds no new blocker, at most three times.

"Bulletproof" here means: survived every attack in the passes, with the remaining risks named. It never means "cannot fail".

## Install

**Claude Code:** copy the `overthink` folder into `~/.claude/skills/` (all projects) or `.claude/skills/` in one project.

```bash
git clone https://github.com/nichitasacolic/overthink-skill
cp -r overthink-skill/overthink ~/.claude/skills/
```

**Other agents** that read `SKILL.md` folders (Agent Skills format): put the `overthink` folder where your agent looks for skills.

## Use

Say `/overthink`, "overthink this", "bulletproof this", "pressure-test this" or "what am I missing", with the idea, plan or draft. Good before sending, submitting or committing to something hard to undo. It skips trivial questions.

## What you get

1. Verdict: Bulletproof / Survives with conditions / Not yet
2. The hardened version, ready to use
3. Surviving risks, with severity and mitigation
4. Facts still not verified
5. What was cut and why
6. What the passes did not test
7. Parking lot for tangents
8. One next action

## Files

- `overthink/SKILL.md`: the method
- `overthink/intrusive-thoughts.md`: the question library for each pass

## License

MIT
