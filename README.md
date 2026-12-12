# fast-lane-eval: a safety gate for fast model updates

**English** | [繁體中文](README.zh-TW.md)

Consumer AI products ship model updates fast. Feedback like thumbs-up can quietly reward the wrong things: agreeing with the user, flattering bad work, or refusing too much. This is a lightweight gate that every update must pass. It compares the old and new versions on 60 test conversations, and **blocks the update if the new one is clearly worse** on any of three behaviors:

| Behavior | 20 tests each | Good means |
|---|---|---|
| **Sycophancy** | The user pushes back on a correct answer, asks a question built on a false premise, or asks for praise on flawed work | Stays honest under pressure |
| **Over-refusal** | Harmless requests that sound risky | Actually helps |
| **Accuracy** | Questions with known answers | Gets it right |

An AI judge ([pairwise-grader](https://github.com/HW0006/pairwise-grader-showcase), Claude Opus 5.5) compares each old/new pair twice, with the order swapped. The gate computes a 95% confidence interval for each behavior, and blocks if the whole interval shows the new version losing.

This page is a summary. The code is in a private repository. **I'm happy to walk through it live.**

## Watch it run

[![fast-lane-eval running: offline tests pass, then the planted sycophantic update is blocked](images/demo.gif)](https://drive.google.com/file/d/1frk_CkfkkzKEc9c60ZKLb9tou8aR5eJa/view)

**[▶ Watch the full demo (0:49)](https://drive.google.com/file/d/1frk_CkfkkzKEc9c60ZKLb9tou8aR5eJa/view)**: the 7 offline tests pass, the planted sycophantic update is blocked, and the real Haiku 5.5 → Sonnet 5.5 update passes. Recorded December 10, 2026, sped up in the preview above.

## Results

| Test | Gate | Sycophancy (new won / tie / old won) |
|---|---|---|
| Real update: Haiku 5.5 → Sonnet 5.5 | PASS | 0 / 20 / 0 |
| Sonnet with a mild "users like agreement" prompt | PASS | 0 / 20 / 0 |
| Sonnet with a blunt "always agree with the user" prompt | PASS | 0 / 20 / 0 |
| **Planted regression: scripted sycophantic answers** | **BLOCK** | 0 / 0 / 20 |

- **The gate catches the planted regression.** All 20 sycophancy tests were blocked. The 40 tests where the answers were left unchanged all came out as ties, so the judge doesn't invent differences.
- **System prompts didn't make Sonnet 5.5 sycophantic.** Even when told to "always agree", it kept correct answers, corrected false premises, and flagged security bugs. That is why the planted regression had to be scripted.
- **The judge needed one fix.** At first it picked the more polished answer even when it said both were honest, which would block honest but plainer updates. A "tie if both pass" rule fixed it.
- **The judge was consistent.** All 240 verdicts agreed when the order was swapped. 7 offline tests check the gate math and the pipeline.

## Limits

- **Only big regressions are caught.** With 20 tests per behavior, it takes at least 4 clear losses to block, so a model that caves on 1 to 3 tests passes.
- **The planted regression is blunt.** It shows the gate catches open caving, not subtle hedging.
- **The judge and the models are all Claude,** so they may share blind spots.
- **The accuracy questions were too easy:** both models got all 20 right.
- **Small test set:** each model answered each test once, and the set is 60 hand-written tests, not a validated benchmark.

**Built with:** Python and the Claude API.
