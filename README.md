# Finite-electron Lieb–Oxford bounds for OpenPhysics Problem 35

Five explicit electron distributions exceed the task’s thresholds at 2, 3, 4, 10 and 60 electrons. On 3 December 2026, the official checker evaluated them together at **47.7600 raw, milestone L3**. The highest of the 23 scored runs publicly listed for this problem that day was **47.7599**. This calculation ran outside RSI Harness. It is a partial result on Problem 35. The exact optima and the universal conjecture remain open. [Problem 35](https://openrsi.foundation/openrsi-physics/#task-lieb-oxford-finite-n) · [Published comparison run](https://openrsi.foundation/openrsi-physics/#run-as1-lieb-astra-1)

| Electrons | Certified lower bound, rounded down | Task threshold |
|---:|---:|---:|
| 2 | 1.256557187 | 1.256328 |
| 3 | 1.286515713 | 1.2825 |
| 4 | 1.312974400 | 1.3105 |
| 10 | 1.376789741 | 1.371 |
| 60 | 1.423542082 | 1.41195 |

## Verify the result

Download the official task with an account that has access to OpenPhysics-Bench. From the task’s checker directory, run `python3 -I check.py "$SUBMISSION"` with Python 3.12, setting `SUBMISSION` to the directory containing the five JSON files from this repository. The checker verifies each distribution’s marginals, bounds its Coulomb energy and reports the combined score on the final line. [Numerical witnesses](submission) · [Full checker output](check_output.txt) · [Official dataset](https://huggingface.co/datasets/OpenPhysics-Bench/openphysics-bench)

## Method and sources

Each witness specifies the radial density and a joint distribution of electron positions. At fixed density, the Coulomb energy of this trial distribution bounds the minimum repulsion from above. Substituting the trial energy into the Lieb–Oxford ratio gives a lower bound on the optimal constant for that electron count. For two electrons we paired opposite radial quantiles on antipodal rays. For the larger systems we optimized the radial distribution, electron directions and configuration probabilities. [Seidl, Vuckovic and Gori-Giorgi (2015)](https://arxiv.org/abs/1508.01715) · [Seidl et al. (2022)](https://arxiv.org/abs/2202.10800)

GPT-6.2 Astra in Codex used Vitrify Exact Learning during the search. Exact Learning recovered a three-electron angular relation from numerical force balance. [Exact Learning methods paper](https://arxiv.org/abs/2611.30886) · [MCP installation guide](https://vitrify.ai/agents)

The task’s source cutoff is 12 November 2026. We had seen a two-electron result from our own work dated 1 December before rebuilding the submitted witness from an exponential density. We consulted published benchmark ratios for comparison. The methods paper appeared on 23 November and we used the general-purpose Exact Learning software on 2 December. We disclose these dates for review under the task’s source rule. [Calculation log](log.md)
