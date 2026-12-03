# E's Capstone Analysis

[Capstone Analysis.pdf](<Capstone Analysis.pdf>) is E's updated six-page contribution, received for synchronization on December 3, 2026. The filename and internal title follow E's chosen name. It primarily interprets experimental graphs and performance results, with policy, data-structure, and methodology notes. The received PDF is preserved byte for byte.

The [four-page final team report](../technical_report.pdf), authored and integrated by A, remains the submission report. Its [editable Word copy](../technical_report.docx) is unchanged. E's analysis is supporting material.

## Changes in this delivery

- Replaces the internal title with `Capstone Analysis` and identifies the Custom policy as LA-GDSF.
- Corrects admission rejection to a strictly lower candidate score, consistent with equality being admitted.
- Uses four primary policies and 72 deterministic replays; removes CUSTOM_NOADM from the official evaluation description and table.
- Adds workload characterization: 3000 requests, 21 distinct resources, six clients per trace, request volumes, concentration and oversized counts at 5 MiB.
- Separates Figures 4 and 5 with adjacent captions; corrects the client/policy figure captions, supplies the student-06 and student-02 latency differences, and narrows the traffic/client conclusions to mixed.
- Explains 10 MiB convergence using the 19 nonvideo resources totaling 6390784 bytes, and identifies the 1884160-byte PDF relevant to the sequential 1-to-2 MiB change.

These replace several issues recorded for the previous version. Exact measurements remain in [global results](../../evaluation/runs.csv), [client results](../../evaluation/per_client.csv) and [workload characterization](../../evaluation/characterization/).

## Contents and reading notes

| Pages | Main material |
|---|---|
| 1-2 | LA-GDSF, policy metadata complexity, methodology and workload profiles |
| 3 | Six clients on mixed at 5 MiB, unequal latency gains and evictions |
| 4 | Mixed-workload policy trade-offs at 5 MiB and capacity/latency curves |
| 5-6 | Capacity, hit-ratio and traffic relationships, with conclusions |

The original wording still needs the following interpretation when used as supporting material:

| Location | Clarification |
|---|---|
| Page 1, opening victim-selection explanation | Victims cover the **space deficit**, `max(used_bytes + incoming_size - capacity, 0)`, rather than necessarily the full incoming size. The later paragraph already uses the deficit correctly. |
| Page 5, hit ratio versus latency | These metrics need not move in opposite directions. Mixed LFU from 1 to 2 MiB drops in both hit ratio (51.23% to 50.13%) and mean response (260.27 to 250.73 ms); identities and origin latencies of hits matter. |
| Page 6, convergence wording | Convergence is observed at the **tested 10 MiB setting**, rather than establishing 10 MiB as an exact threshold. Mixed client/traffic observations refer to the 5 MiB comparison. |

The maintained [Custom specification](../../docs/custom_policy.md) and final team report provide the integrated interpretation. No simulator code, numerical results or final-report files were changed for this document update.

## Version provenance

| Version | File | SHA256 |
|---|---|---|
| Current December 3 delivery | [Capstone Analysis.pdf](<Capstone Analysis.pdf>) | `129237839fd6e6be1037693d76fe3e80cbd625d4dc9f11be8ce05d30268b3cc9` |
| Previous version, reviewed November 28 and published December 1 | [Archived experimental analysis](archive/e_experimental_analysis.pdf) | `5c8c6b0cde009e584e46159cf313eab25ca2b08c00e7d3a98412dfa3e6b5ba91` |

Both original PDFs are retained. The earlier [submission check](../../evaluation/submission_check.md) records clean-export program tests and experiment reproduction; this later document update does not represent another full test or experiment run.
