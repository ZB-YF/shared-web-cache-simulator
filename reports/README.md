# Technical report and source materials

**A authors and integrates the final 3–4 page technical report. E provides data analysis as an input to that report.** The four-page report is published as [PDF](technical_report.pdf) and [editable Word](technical_report.docx). Working drafts and video/presentation scripts remain in the maintainer's private project folder.

| Document | Author or integrator | Purpose |
|---|---|---|
| [technical_report.pdf](technical_report.pdf) / [Word](technical_report.docx) | A integrates the team's contributions | Final four-page team report for submission |
| [analysis/Capstone Analysis.pdf](<analysis/Capstone Analysis.pdf>) | E | Six-page experimental analysis; read with the [integration notes](analysis/README.md) |
| [d_la_gdsf_design.md](../docs/d_la_gdsf_design.md) | D | Original algorithm-design and prototype package; its pilot results are supplementary |

E's updated document is published under her chosen name, `Capstone Analysis.pdf`, including its revised internal title. It remains a six-page supporting analysis, while `technical_report.pdf` is the final four-page team report. The previous November 28 version is retained in [the analysis archive](analysis/archive/e_experimental_analysis.pdf). See [analysis version notes](analysis/README.md) for the December 3 changes. D's December 1 check remains a historical byte-for-byte comparison with the previously published design.

The report's print figures are available as [capacity latency PNG](figures/technical_report/capacity_latency.png) / [SVG](figures/technical_report/capacity_latency.svg) and [workload popularity PNG](figures/technical_report/workload_popularity.png) / [SVG](figures/technical_report/workload_popularity.svg). They present the existing results; the original evaluation figures remain under [evaluation/figures/](../evaluation/figures/).

## Versions and reproduction

The experiments were recorded on November 25, 2026. The unchanged [run configuration](../evaluation/config.json) stores exact input and Python source hashes, rather than a Git commit ID. Its **33 original Python source hashes** match both source snapshot [`4ef0c55944988d2e92c3c30509e2459e0863095f`](https://github.com/ZB-YF/shared-web-cache-simulator/commit/4ef0c55944988d2e92c3c30509e2459e0863095f) and layout baseline [`0dbe27d451bc480f0682f26de7b79ce51d3d4e07`](https://github.com/ZB-YF/shared-web-cache-simulator/commit/0dbe27d451bc480f0682f26de7b79ce51d3d4e07). These are matching snapshots, not a claim that the configuration records the execution's Git HEAD.

The layout change preserved numerical CSVs. The only later-added Python source is C's helper, [`docs/c_lfu_provided_20261125/compare_replay.py`](../docs/c_lfu_provided_20261125/compare_replay.py); its baseline path now points to `evaluation/`. The [reorganization audit](../evaluation/validation/reorganization_review.json) records that difference separately. Original configurations and dated evidence remain unchanged.

This report publication changes report formatting, report assets, and documentation only. It does not change algorithms, input data, or experiment results. The **48 passing tests** are the previously [recorded checks](../evaluation/test_report.md); the suite was not rerun for this report publication. Follow [HOWTO](../HOWTO.md) to reproduce the experiments and use the full-precision [global CSV](../evaluation/runs.csv), [client CSV](../evaluation/per_client.csv), and [configuration](../evaluation/config.json) alongside the report. The final ZIP and all-member video remain separate submission steps.

## Main evaluation

The required three-workload, six-capacity, four-policy study is collected in [evaluation/](../evaluation/):

| Material | Purpose |
|---|---|
| [Global results](../evaluation/runs.csv) | All 72 experiment combinations |
| [Client results](../evaluation/per_client.csv) | 432 client rows, including mixed at 5 MiB |
| [Workload characterization](../evaluation/characterization/) | Input counts, distributions, top five, byte volumes, and oversized counts |
| [Formal figures](../evaluation/figures/) | Six PNG/SVG figure pairs |
| [Findings](../evaluation/findings.md) | Supporting numerical observations and limitations |
| [Program test report](../evaluation/test_report.md) | Executed checks and reproducibility scope |

The report must explain the observed behavior and cover all five assignment questions: the best policy under each metric, workload effects, capacity effects, unequal client benefits, and Custom trade-offs. Use the same inputs and assumptions for fair comparisons, and explain LA-GDSF's lifetime frequency and additional admission rule. Complete results remain in CSV; selected comparisons belong in the short report.

## Design and contributor evidence

| Source | Scope |
|---|---|
| [Simulator architecture](simulator_architecture.md) | A's architecture and data-structure explanation |
| [Custom policy design](custom_policy_design.md) | Edited report section based on D's accepted design |
| [Original LA-GDSF delivery](../docs/d_la_gdsf_design.md) | Preserved D document, with a separate [review](../docs/d_custom_policy_review.md) |
| [E's experimental analysis](<analysis/Capstone Analysis.pdf>) and [reading notes](analysis/README.md) | Original six-page interpretation of workload, policy, capacity, and client results |
| [B's FIFO/LRU review](../docs/b_fifo_lru_review.md) | Accepted baseline-policy validation |
| [C's LFU review](../docs/c_lfu_reference_review.md) and [provided-trace evidence](../docs/c_lfu_provided_20261125.md) | Accepted tests, metric checks, and independent replay evidence |

E's delivered analysis informs A's interpretation and figure selection. A authors and integrates the final team report. D's accepted explanation and existing recording are retained.

## Supplementary material

The earlier ten-seed synthetic study, its original four figure pairs, and its findings are under [supplementary/synthetic/](../supplementary/synthetic/). They can support clearly labeled additional analysis; they are not outcomes of the three instructor-provided traces. Original numerical outputs and configurations are preserved.

See [HOWTO](../HOWTO.md) for reproduction and [requirements](../docs/requirements.md) for report, video, and submission criteria.
