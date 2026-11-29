# root-cause

A Claude Code skill for debugging a failure in code under development. It
finds the cause before changing anything, instead of trying fixes until the
error goes away.

- **Reproduce first**: one command that fails on this bug (ten ways to build
  one, down to a script that walks a person through the clicks), then shrunk
  to the pieces the failure needs.
- **Locate** with the cheapest tool that applies: the whole error, what
  changed (including `git bisect run`), logging at component boundaries,
  tracing a bad value backward, and working versus broken.
- **Three to five ranked candidates, tested one at a time**, each with what
  would prove it false and a verdict.
- **Slow, not broken**: measure a baseline, then bisect or profile against
  that number.
- **Fix the cause**, with a failing test first, one change, and no cleanups
  on the way.
- **Three failed fixes, then stop** and talk about the design. With the
  [architecture-review](https://github.com/milenkotomic/architecture-review)
  plugin installed, it offers a review of the area the fixes failed in.

It is for code you can run and change locally. It is not for a running system
that feels wrong or has an alert firing; that is incident triage (see
[homelab-triage](https://github.com/milenkotomic/homelab-triage) for a
read-only example).

## Install

```
claude plugin marketplace add milenkotomic/claude-plugins
claude plugin install root-cause@milenkotomic
```

## Use

In Claude Code: "debug this", "find the root cause", "why does this test fail
only in CI", "stop guessing", or in Spanish "depura esto", "por qué falla".
Or `/root-cause:root-cause [failing command, test or symptom]`.

It does not load for an error whose cause is written in the message; those
just get fixed.

## Layout

- `skills/root-cause/SKILL.md`: the rules, the steps and the report format
- `skills/root-cause/references/debugging.md`: reasoning rules (root cause
  before fix, the error site is not the cause, change is the signal, one
  hypothesis at a time, three failed fixes)
- `skills/root-cause/references/repro.md`: ways to build the failing command,
  and the script for a person in the loop

## Credits

The structure takes inspiration from the systematic-debugging skill in
[obra/superpowers](https://github.com/obra/superpowers) (MIT). The repro
ladder, the shrink step, the ranked candidates and the script for a person in
the loop are adapted from the diagnosing-bugs skill in
[mattpocock/skills](https://github.com/mattpocock/skills) (MIT).

## License

MIT
