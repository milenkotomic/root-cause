# root-cause

A Claude Code skill for debugging a failure in code under development. It
finds the cause before changing anything, instead of trying fixes until the
error goes away.

- **Reproduce first**: one command that fails, or a failure rate.
- **Locate** with the cheapest tool that applies: the whole error, what
  changed (including `git bisect run`), logging at component boundaries,
  tracing a bad value backward, and working versus broken.
- **One hypothesis at a time**, each with what would prove it false and a
  verdict.
- **Fix the cause**, with a failing test first, one change, and no cleanups
  on the way.
- **Three failed fixes, then stop** and talk about the design.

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

## Credits

The structure takes inspiration from the systematic-debugging skill in
[obra/superpowers](https://github.com/obra/superpowers) (MIT).

## License

MIT
