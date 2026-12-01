# E's experimental analysis

[e_experimental_analysis.pdf](e_experimental_analysis.pdf) is E's six-page contribution, originally delivered as `Capstone Technical Report.pdf`. It primarily interprets experimental graphs and results, with additional policy, data-structure, and methodology notes. It is supporting analysis for the [four-page final team report](../technical_report.pdf), which A authors and integrates.

The filename identifies the document's contribution and purpose. The received PDF, including its original internal title, is preserved byte for byte. Its content matches the version reviewed on November 28, 2026; the December 1 check classifies and publishes that available version rather than establishing a newer revision.

## Contents

| Pages | Main material |
|---|---|
| 1-2 | Custom scoring and admission, policy metadata complexity, experiment assumptions |
| 3 | Six clients on the mixed workload at 5 MiB; unequal latency gains and evictions |
| 4 | Mixed-workload policy trade-offs at 5 MiB and capacity/latency curves |
| 5-6 | Capacity/hit-ratio/traffic relationships and conclusions |

The final team report combines these observations with workload characterization, corrected policy rules, complete metric definitions, comparative results, and limitations within the required four pages. Use [technical_report.pdf](../technical_report.pdf) for the report deliverable and [technical_report.docx](../technical_report.docx) for editing.

## Reading notes

The analysis uses the provided-workload results. The following clarifications keep its original wording separate from the maintained implementation and final conclusions:

| Location in E's PDF | Clarification |
|---|---|
| Page 1, victim selection | Victims must cover the **space deficit**, `max(used_bytes + incoming_size - capacity, 0)`. The later paragraph uses this rule; the opening paragraph instead describes covering the full incoming size. |
| Page 1, admission equality | Reject only when the candidate score is **strictly lower** than the maximum planned-victim score. Equal scores are admitted, as implemented in [Custom](../../cache_simulator/policies/custom.py) and specified in [the maintained design](../../docs/custom_policy.md). |
| Page 2, five policies versus 72 replays | The official matrix is **3 workloads x 6 capacities x 4 policies = 72**: FIFO, LRU, LFU, CUSTOM. CUSTOM_NOADM belongs to the separate [synthetic ablation](../../supplementary/synthetic/), not these 72 results. |
| Pages 3-4, captions | Figure 1 shows **mixed at 5 MiB**, six clients, and both hit ratio and latency. Figure 2 compares **four policies**, also on mixed at 5 MiB. |
| Pages 4-6, scope of conclusions | Custom's lower byte-hit ratio and higher traffic apply to **mixed at 5 MiB**. At that capacity Custom has the highest byte-hit ratio and lowest traffic on sequential and repetitive. All-six-client latency gains likewise describe mixed at 5 MiB. |
| Page 5, hit ratio versus latency | The metrics need not move in opposite directions: mixed LFU from 1 to 2 MiB drops in both hit ratio (51.23% to 50.13%) and latency (260.27 to 250.73 ms). The identities and origin latencies of hits matter. |
| Pages 5-6, figures and convergence | The page-5 image contains traffic/hit-ratio and hit-ratio/capacity panels; the Figure 5 caption is separated onto page 6. Convergence is **observed at the tested 10 MiB setting**; the report does not establish 10 MiB as an exact threshold. |

These are integration notes, not changes to E's original PDF. Exact measurements remain in [global results](../../evaluation/runs.csv), [client results](../../evaluation/per_client.csv), and [workload characterization](../../evaluation/characterization/). Existing [test evidence](../../evaluation/test_report.md) retains its recorded scope; publishing this analysis does not rerun the experiments or tests.

## File provenance

- Contributor and route: E, delivered through Google Drive and manually integrated by A.
- Original filename: `Capstone Technical Report.pdf`.
- Repository filename: `reports/analysis/e_experimental_analysis.pdf`.
- Pages: 6.
- SHA256: `5c8c6b0cde009e584e46159cf313eab25ca2b08c00e7d3a98412dfa3e6b5ba91`.
- Checked for publication: December 1, 2026. No simulator algorithms, experiment CSVs, or final-report files were changed for this publication.
