# Experiment report – testing-shipping

**Participant:** Elif Naz Topçu  
**Date:** 1 January 2027  
**Status:** Blind review completed

## Objective

Evaluate whether adding the `test-strength` skill changes Codex's testing approach, correctness checks and execution time on a small shipping-price project.

## Method

Two copies of the same original workspace were prepared. The second contained `.agents/skills/test-strength/SKILL.md`; the first did not. Each run was started in a separate Codex session using the same model, limited reasoning setting and original prompt. The participant measured elapsed time with a stopwatch, and Codex's displayed time was recorded separately. No additional implementation prompt was sent during the measured runs. A subsequent read-only query was used to locate the first run's saved output and was excluded from the timing.

## Results

| Metric | Without skill | With skill |
|---|---:|---:|
| Model | GPT-6.3 Astra | GPT-6.3 Astra |
| Reasoning setting | Limited (Sınırlı) | Limited (Sınırlı) |
| Stopwatch time | 50 seconds | 60 seconds |
| Codex displayed time | 45 seconds | 58 seconds |
| Tests passed | 49/49 | 51/51 |
| Failed tests after changes | 0 | 0 |
| Code issues addressed | 2 | 2 |
| Mutation testing | Not reported | 8/8 simulated faults detected (Codex-reported) |
| Skill file read | No skill file supplied | Confirmed by activity log |
| Blind review score | 10/10 | 8/10 |

Both outputs correct free-shipping eligibility for orders over 20 kg and reject invalid country codes using an own-property check. Both test suites exercise shipping rates, boundary values, country restrictions, island surcharges, express delivery and delivery-time cutoffs.

The second run took 10 seconds longer by stopwatch (20% longer) and produced two additional passing tests. It also reported performing eight deliberate fault checks, all detected by its tests. No equivalent mutation-testing result was reported for the first run; this does not establish that its tests would miss those faults.

## Evidence and verification

The Codex activity log for the second run showed:
```powershell
Get-Content .agents/skills/test-strength/SKILL.md
```
This establishes that Codex read the skill file; it does not separately establish automatic skill registration or loading.

Both final archives were independently executed using Node.js v24.24.0, with full logs in `evidence/`. The independent run confirmed 49/49 and 51/51 passing tests respectively. The eight deliberate fault checks were not independently repeated. The original output files are preserved without changes.

## Observations

The skill-assisted run reported a more explicit fault-detection strategy, while both runs produced passing test suites and addressed the same two code issues. The extra time may reflect additional verification work. Passing tests alone do not establish that every shipping rule is correctly covered or that the skill-assisted tests are stronger. A single run per condition also cannot establish a general causal effect.

## Blind review – Gözde

The reviewer evaluated two anonymized result packages. After the scores were submitted, the mapping was checked by rerunning the supplied packages: A passed 51/51 tests (with skill) and B passed 49/49 (without skill).

| Criterion | A — With skill | B — Without skill |
|---|---:|---:|
| 1 | 2 | 2 |
| 2 | 1 | 2 |
| 3 | 2 | 2 |
| 4 | 1 | 2 |
| 5 | 2 | 2 |
| **Total** | **8/10** | **10/10** |

Reviewer comment: “b daha kapsamli geldi bana” (B seemed more comprehensive to me).

See the [original PR review update](https://github.com/elifnaztopcu/codex-skill-test/pull/1#issuecomment-8282870593). The A archive supplied for verification also contains a nested B ZIP; whether the reviewer received or opened that nested file is unknown, so this is a possible limitation of the blind review.

## Final conclusion

The skill-assisted run produced two more passing tests and reported eight successful mutation checks, but took 10 seconds longer. The reviewer rated the no-skill output 10/10 and the skill-assisted output 8/10, finding B more comprehensive. This indicates a mixed result for this experiment, not a general advantage for either approach. More repeated trials and independent fault checks would be needed to establish a reliable difference.
