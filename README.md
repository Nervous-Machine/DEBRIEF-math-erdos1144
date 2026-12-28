# DEBRIEF-math-erdos1144

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed solution of Erdős Problem #1144 (large positive fluctuations of a random completely multiplicative function)**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 3. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

Let f be a random completely multiplicative function, with f(p) equal to +1 or -1 independently and with equal chance for each prime p. Is it true that, with probability 1, the upper limit of the sum of f(m) for m up to N, divided by the square root of N, is infinite? Atherfold gave an almost sure upper bound of the square root of N times a power of log N.

Source: https://www.erdosproblems.com/1144 (posed: Erdős; related to Problem 520).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/1144.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `59a0aa9fb28bc97bbafa3218185ab0f27b8faf36`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claims

**H. Gou and M. W. Xu**, using none stated in the sources this register read, submitted 2026-09 at https://arxiv.org/abs/2609.12940.

The paper claims, as its first main result, that the upper limit is infinite almost surely for independent uniform signs on the primes extended completely multiplicatively. This register has read the paper's title and its citation in formal-conjectures, not the paper.

Artifacts, pinned:

- an arXiv preprint: arXiv:2609.12940 "Large fluctuations of extended Rademacher random multiplicative functions" (published 2026-09, last revised not read)

**Sigurd Høystad**, using not stated in the part of the repository this register read, submitted 2026-12-19 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-19-000057.

A Lean development of the statement on any probability space, with a single comparison target and a statement file that uses Mathlib only. The repository describes itself as a port of a development from September 2026 and includes a guide to reading the statement, noting that it is the positive excursions that matter.

Artifacts, pinned:

- a public repository: github.com/saasom/Erdos1144 at commit 697b6acea81a61f4016ae817c339863d94ffb0a2 (2026-12-15); licence present; terms not read; 479 Lean files; has a lakefile

Status on the problem page as of 2026-12-28: listed as open, with a Lean formalisation recorded; two proof claims counted; not marked accepted by the site.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos1144.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
