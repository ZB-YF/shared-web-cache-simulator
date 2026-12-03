# Final submission check

Checked December 3, 2026 against GitHub main snapshot [`2e3824c`](https://github.com/ZB-YF/shared-web-cache-simulator/commit/2e3824cc47fbd7dd0e34aec2dbe3f4699d526424), including merged PR #5. A Git ZIP export was extracted into a clean directory and tested without the maintainer's private planning, existing outputs, or Git checkout metadata.

**The source, instructions, experiments, figures, and final report meet the checked package requirements.** The maintainer reports that the video is recorded. Its YouTube upload and the final ZIP/link submission on Brightspace remain to be completed.

## Requirement coverage

| Requirement | Evidence and outcome |
|---|---|
| Team of four or five | Five contributors, A-E, are documented in [README](../README.md) |
| Source code and four policies | [main.py](../main.py), [shared engine](../cache_simulator/), FIFO, LRU, LFU and CUSTOM are present and execute successfully |
| Executable or build/run instructions | Python 3.10+ requires no compilation; [HOWTO](../HOWTO.md) gives setup, input files, parameters and run commands; checked with Python 3.14.2 |
| README | Project structure, implementation, design choices, contribution attribution and result/report entry points are documented |
| Correctness | Fresh automated suite: **48 passed**; FIFO/LRU/LFU each match **15 reference requests x 10 fields** |
| Structured experimental results | **72** workload/capacity/policy combinations and **432** client rows reproduced; global, client and four characterization CSVs match published bytes |
| Result verification | Independent event accounting matches **6552** metric values across **216000** request events; a freshly generated matrix passes strict source-hash verification |
| Graphs | Six formal PNG/SVG figure pairs are included and regenerated successfully, covering workload characteristics, policies, capacities, storage and mixed-client performance |
| Technical report | [Final team report](../reports/technical_report.pdf) is **four pages**, with Custom design, methodology, findings, limitations and conclusions; all pages visually reviewed |
| Contributor analysis | [E's six-page analysis](../reports/analysis/) is clearly classified as supporting material, separate from the four-page final report |
| Reproducible ZIP | Clean Git source export contains the source, input data, instructions, scripts, original results/configs, figures, tests and final report; fresh CLI runs succeed inside and outside its project directory |
| Prerecorded presentation | Recorded, according to the maintainer's December 3 update; YouTube link pending |
| Submission platform | Upload the project ZIP and submit the YouTube link on **Brightspace**; GitHub publication alone does not submit the assignment |
| Deadline | **Friday, December 4, 2026 at 17:59 Shanghai time** |

## Reproduction checks

Executed from the extracted project directory, using new output directories:

```bash
python3 main.py --validate-only
python3 -m unittest discover -s tests -v
python3 -m experiments.validate_reference
python3 main.py --requests data/workloads/provided/requests_mixed.csv --policy CUSTOM --capacity 5242880 --output-dir results/submission_cli
python3 -m experiments.provided --output-dir results/submission_matrix
python3 -m experiments.verify_provided --results-dir results/submission_matrix
python3 -m experiments.verify_provided --results-dir evaluation --allow-source-drift
python3 -m experiments.plot_provided --results-dir results/submission_matrix --output-dir results/submission_figures
```

The CLI exports all four expected files: `requests.csv`, `summary.json`, `per_client.csv` and `config.json`. The fresh mixed/Custom/5 MiB run reports 2582 hits from 3000 requests, 168.633333 ms mean response, 13342135296 origin bytes, 25 evictions and 234 oversized requests, matching the published matrix.

The six reproduced CSVs are byte-identical to the published files. `characterization/hypotheses.md` has identical text apart from its generation timestamp. Fresh configuration timestamps and source-set metadata correctly describe the new execution; the historical published configurations remain unchanged.

All 33 original Python source hashes recorded in the published matrix still match. Its historical verification records exactly one additional source, C's `docs/c_lfu_provided_20261125/compare_replay.py`. A new matrix records all 34 current Python sources and verifies strictly. The present documentation update changes no Python sources, inputs, numerical results, figures or report files.

See [structured evidence](validation/submission_check.json) and [captured output](validation/submission_check.log). `<AUDIT_ROOT>` and `<PROJECT_ROOT>` in those records replace local filesystem paths. The clean audit export's checksum identifies the tested baseline archive; the final delivery ZIP can also include this subsequent documentation-only update.

## Complete the external submission

1. Upload the recorded five-person presentation to YouTube; Unlisted visibility is allowed. Confirm **10 minutes total**, participation by all five members, and coverage of overview, design, live trace/statistics demo, findings and individual contributions. Video content and duration were not independently reviewed in this repository audit.
2. Open the uploaded link to verify playback and access.
3. Submit the complete project ZIP and the YouTube link through Brightspace before the deadline, and confirm the submission receipt.

The local delivery ZIP is generated from tracked repository files. Private presentation drafts, local caches and ad hoc recording outputs are not part of that export.
