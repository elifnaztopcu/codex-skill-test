# Codex skill test — NEXA Fellowship Week 4 / Task 2

Participant: Elif Naz Topçu. Topic: testing-shipping.

This repository compares two separate Codex runs using the same prompt and model setting, with and without the test-strength skill.

- [Experiment report](experiment-report.md): method, measured times, test results, limitations and pending reviewer feedback.
- [Complete experiment archive](NEXA-Week4-Task2.zip): original prompt, both final code and test outputs, the skill file, and independent test logs. Extract it to inspect or reproduce the tests.

The two runs passed 49/49 and 51/51 tests on independent re-execution. Blind review is pending; do not share this repository with the reviewer before the blind evaluation is submitted.

To reproduce the tests, extract the archive and run npm test inside each of the two result directories (Node.js 22+ recommended).

## Source and license

The original testing-shipping workspace, prompt and test-strength skill are from [gorkemergune/claude-workflow-lab](https://github.com/gorkemergune/claude-workflow-lab) (Apache-2.0). See LICENSE. Both result folders contain the participant’s Codex-modified outputs; in particular, src/shipping.mjs and test/shipping.test.mjs were modified during the experiments. The results are preserved as produced.
