# 2026-12-09 · DGX Spark Class

A model scorecard round on Arm Cortex-X925 + Cortex-A725 (20 cores) · NVIDIA GB10 · 122 GB: 5 models across 4 task sets. Every round is listed in the [model scorecard](https://gezel.com/docs/model-scorecard/), with its results side by side in one table.

<div class="hb-scorecard-round hb-scorecard-round-page">
<p class="hb-scorecard-stamp"><strong>Arm Cortex-X925 + Cortex-A725 (20 cores) · NVIDIA GB10 · 122 GB · llama-cpp · 3 trials per task · 2026-12-09 · gezel 58eb4ba2 · catalog gilde 6af06f315 + Qwen4 Q2/Q3/Q8 entries (unpublished) + eval-only unsloth Q4 entry</strong></p>
<p class="hb-scorecard-round-note">Qwen4 35B-A3B at five quantizations on a DGX Spark (NVIDIA GB10, Linux) with native 0.1.66: llama.cpp v1.1.1 (build 12977) on CUDA 13.0. unsloth's UD-Q2_K_XL and UD-Q3_K_XL, the catalog's ggml-org Q4_K_M, unsloth's UD-Q4_K_XL (an eval-only comparison, not in the catalog) and ggml-org's Q8_0 each ran every scenario three times at their catalog settings, all with MTP speculation: 645 trials, December 9–10, 2026. None was repeated, replaced or set aside. The Q4 passed 125 of 129, Q2 123, Q3 124, the unsloth Q4 122 and Q8 125, and Claude Sonnet 5.5's reviews ranged from 6.81 to 6.94; no difference from the catalog Q4 is significant. Smaller decodes faster: paired by scenario, Q2 19% faster than the Q4 and Q8 15% slower. Three code-change books are reviewed on their work record (tool calls, test runs, edits and the final change), since their outcome tasks write none of the notes their rubrics name. Memory is not shown: the GB10 shares its memory with the GPU in a way the measurement cannot see; the full results give each build's resident weights and the machine's peak memory. Artifact reviews are by Claude Sonnet 5.5, one column per rubric.</p>
<p class="hb-scorecard-memory-note">Memory isn't shown for this round. This machine's graphics chip shares the computer's memory in a way our measurement can't see, so the number would read far below what the model really uses.</p>
<div class="hb-scorecard-suite" data-hb-suite="core">
<h5 class="hb-scorecard-suite-title">General capability</h5>
<table><thead><tr><th>Model</th><th>Size</th><th>Tasks passed</th><th>Context</th></tr></thead><tbody><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q2) · MTP (kv: f16)</td><td>35B</td><td>33/33 (100%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q3) · MTP (kv: f16)</td><td>35B</td><td>33/33 (100%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q4) · MTP (kv: f16)</td><td>35B</td><td>33/33 (100%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q8) · MTP (kv: f16)</td><td>35B</td><td>33/33 (100%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b-q4-ud" data-hb-tier="medium"><td>Qwen4 (35B-A3B, unsloth Q4) · MTP (kv: f16)</td><td>35B</td><td>32/33 (97%)</td><td>256K</td></tr></tbody></table>
<h6>Task performance</h6>
<p>Task measurements include failures within each stated period or comparison subset. Measurement methods and exclusions are stated in period labels and round notes. Values are per-trial medians (minimum–maximum; sample count), not admission probes. Wall time includes tools. System RSS and GPU memory are separate peak measurements; do not add their medians. Periods remain separate because hardware performance can change.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">Trials</th><th scope="col">Output (tok/s)</th><th scope="col">Prefill (tok/s)</th><th scope="col">Wall time (min)</th><th scope="col">Peak system RSS (GiB)</th><th scope="col">Peak GPU memory (GiB)</th></tr></thead><tbody>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q2) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>33</td><td>97.72 (78.92–112.20; n=33)</td><td>1,703.75 (1,362.53–1,842.62; n=33)</td><td>1.0 (0.3–3.0; n=33)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q3) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>33</td><td>92.56 (74.14–100.39; n=33)</td><td>1,713.22 (1,371.59–1,810.52; n=33)</td><td>0.9 (0.3–5.1; n=33)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>33</td><td>82.84 (68.50–89.87; n=33)</td><td>1,713.42 (1,530.16–1,809.74; n=33)</td><td>0.9 (0.4–2.6; n=33)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q8) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>33</td><td>69.58 (59.22–77.09; n=33)</td><td>1,346.26 (1,205.84–1,420.92; n=33)</td><td>1.2 (0.4–4.5; n=33)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b-q4-ud" data-hb-tier="medium"><td>Qwen4 (35B-A3B, unsloth Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>33</td><td>89.81 (68.91–95.45; n=33)</td><td>1,617.18 (1,341.92–1,694.00; n=33)</td><td>1.0 (0.4–2.4; n=33)</td><td>—</td><td>—</td></tr>
</tbody></table>
<h6>Artifact reviews</h6>
<p>Advisory means out of 10, with eligible artifact counts. Rubrics are separate and are not a combined model score. A dash means no eligible artifact was scored under that rubric. Missing artifacts have no score; excluded reviews do not enter these means. Not applicable means the task had no applicable qualitative rubric. Judge: anthropic-cli/claude-sonnet-5-5. Review identity and limitations are recorded with the evaluation.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">HTML quality</th><th scope="col">No artifact</th><th scope="col">Excluded reviews</th><th scope="col">Not applicable</th></tr></thead><tbody>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q2) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>6.46/10 (9 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q3) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>5.98/10 (9 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>6.27/10 (9 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q8) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>6.13/10 (9 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
<tr data-hb-model="qwen4-35b-a3b-q4-ud" data-hb-tier="medium"><td>Qwen4 (35B-A3B, unsloth Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>6.50/10 (9 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
</tbody></table>
<p class="hb-scorecard-taskcount">Tasks in this set: 11.</p>
</div>
<div class="hb-scorecard-suite" data-hb-suite="productivity">
<h5 class="hb-scorecard-suite-title">Office and knowledge work</h5>
<table><thead><tr><th>Model</th><th>Size</th><th>Tasks passed</th><th>Context</th></tr></thead><tbody><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q4) · MTP (kv: f16)</td><td>35B</td><td>38/39 (97%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q3) · MTP (kv: f16)</td><td>35B</td><td>37/39 (95%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b-q4-ud" data-hb-tier="medium"><td>Qwen4 (35B-A3B, unsloth Q4) · MTP (kv: f16)</td><td>35B</td><td>37/39 (95%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q2) · MTP (kv: f16)</td><td>35B</td><td>36/39 (92%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q8) · MTP (kv: f16)</td><td>35B</td><td>36/39 (92%)</td><td>256K</td></tr></tbody></table>
<h6>Task performance</h6>
<p>Task measurements include failures within each stated period or comparison subset. Measurement methods and exclusions are stated in period labels and round notes. Values are per-trial medians (minimum–maximum; sample count), not admission probes. Wall time includes tools. System RSS and GPU memory are separate peak measurements; do not add their medians. Periods remain separate because hardware performance can change.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">Trials</th><th scope="col">Output (tok/s)</th><th scope="col">Prefill (tok/s)</th><th scope="col">Wall time (min)</th><th scope="col">Peak system RSS (GiB)</th><th scope="col">Peak GPU memory (GiB)</th></tr></thead><tbody>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>39</td><td>77.90 (69.09–84.84; n=39)</td><td>1,683.92 (1,496.65–1,839.41; n=39)</td><td>1.7 (0.6–3.5; n=39)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q3) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>39</td><td>84.70 (72.39–95.74; n=39)</td><td>1,681.09 (1,438.87–1,821.93; n=39)</td><td>1.9 (0.5–4.2; n=39)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b-q4-ud" data-hb-tier="medium"><td>Qwen4 (35B-A3B, unsloth Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>39</td><td>81.67 (69.53–89.30; n=39)</td><td>1,640.92 (1,344.95–1,721.22; n=39)</td><td>1.8 (0.5–3.9; n=39)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q2) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>39</td><td>90.79 (79.71–105.45; n=39)</td><td>1,685.57 (1,299.59–1,833.70; n=39)</td><td>1.7 (0.5–5.4; n=39)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q8) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>39</td><td>65.83 (59.48–71.56; n=39)</td><td>1,345.22 (1,159.30–1,427.33; n=39)</td><td>2.0 (0.7–6.4; n=39)</td><td>—</td><td>—</td></tr>
</tbody></table>
<h6>Artifact reviews</h6>
<p>Advisory means out of 10, with eligible artifact counts. Rubrics are separate and are not a combined model score. A dash means no eligible artifact was scored under that rubric. Missing artifacts have no score; excluded reviews do not enter these means. Not applicable means the task had no applicable qualitative rubric. Judge: anthropic-cli/claude-sonnet-5-5. Review identity and limitations are recorded with the evaluation.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">craftbook-ab-test-readout</th><th scope="col">craftbook-annotated-bibliography</th><th scope="col">craftbook-powerpoint-deck</th><th scope="col">craftbook-research-to-document</th><th scope="col">craftbook-spreadsheet-model</th><th scope="col">craftbook-week-plan</th><th scope="col">docblocks-theme-roundtrip</th><th scope="col">meeting-followup</th><th scope="col">wikipedia-research-brief</th><th scope="col">No artifact</th><th scope="col">Excluded reviews</th><th scope="col">Not applicable</th></tr></thead><tbody>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>8.77/10 (3 pieces)</td><td>7.10/10 (3 pieces)</td><td>6.03/10 (3 pieces)</td><td>8.10/10 (3 pieces)</td><td>6.50/10 (3 pieces)</td><td>6.70/10 (3 pieces)</td><td>6.57/10 (3 pieces)</td><td>6.37/10 (3 pieces)</td><td>7.27/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q3) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>8.67/10 (3 pieces)</td><td>6.87/10 (3 pieces)</td><td>5.53/10 (3 pieces)</td><td>8.10/10 (3 pieces)</td><td>6.33/10 (3 pieces)</td><td>6.43/10 (3 pieces)</td><td>6.77/10 (3 pieces)</td><td>6.27/10 (3 pieces)</td><td>7.53/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
<tr data-hb-model="qwen4-35b-a3b-q4-ud" data-hb-tier="medium"><td>Qwen4 (35B-A3B, unsloth Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>8.47/10 (3 pieces)</td><td>7.13/10 (3 pieces)</td><td>5.87/10 (3 pieces)</td><td>7.90/10 (3 pieces)</td><td>6.50/10 (3 pieces)</td><td>7.53/10 (3 pieces)</td><td>5.87/10 (3 pieces)</td><td>6.10/10 (3 pieces)</td><td>7.43/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q2) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>8.53/10 (3 pieces)</td><td>6.93/10 (3 pieces)</td><td>5.60/10 (3 pieces)</td><td>8.10/10 (3 pieces)</td><td>6.50/10 (3 pieces)</td><td>6.67/10 (3 pieces)</td><td>5.90/10 (3 pieces)</td><td>6.60/10 (3 pieces)</td><td>7.60/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q8) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>8.57/10 (3 pieces)</td><td>6.50/10 (3 pieces)</td><td>5.77/10 (3 pieces)</td><td>8.00/10 (3 pieces)</td><td>6.17/10 (3 pieces)</td><td>6.87/10 (3 pieces)</td><td>6.57/10 (3 pieces)</td><td>6.00/10 (3 pieces)</td><td>7.53/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
</tbody></table>
<p class="hb-scorecard-taskcount">Tasks in this set: 13.</p>
</div>
<div class="hb-scorecard-suite" data-hb-suite="developer">
<h5 class="hb-scorecard-suite-title">Engineering work</h5>
<table><thead><tr><th>Model</th><th>Size</th><th>Tasks passed</th><th>Context</th></tr></thead><tbody><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q2) · MTP (kv: f16)</td><td>35B</td><td>30/30 (100%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q3) · MTP (kv: f16)</td><td>35B</td><td>30/30 (100%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q4) · MTP (kv: f16)</td><td>35B</td><td>30/30 (100%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q8) · MTP (kv: f16)</td><td>35B</td><td>30/30 (100%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b-q4-ud" data-hb-tier="medium"><td>Qwen4 (35B-A3B, unsloth Q4) · MTP (kv: f16)</td><td>35B</td><td>30/30 (100%)</td><td>256K</td></tr></tbody></table>
<h6>Task performance</h6>
<p>Task measurements include failures within each stated period or comparison subset. Measurement methods and exclusions are stated in period labels and round notes. Values are per-trial medians (minimum–maximum; sample count), not admission probes. Wall time includes tools. System RSS and GPU memory are separate peak measurements; do not add their medians. Periods remain separate because hardware performance can change.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">Trials</th><th scope="col">Output (tok/s)</th><th scope="col">Prefill (tok/s)</th><th scope="col">Wall time (min)</th><th scope="col">Peak system RSS (GiB)</th><th scope="col">Peak GPU memory (GiB)</th></tr></thead><tbody>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q2) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>30</td><td>94.16 (83.31–105.04; n=30)</td><td>1,643.86 (1,381.46–1,804.41; n=30)</td><td>1.0 (0.4–6.2; n=30)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q3) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>30</td><td>86.92 (73.58–98.61; n=30)</td><td>1,653.83 (1,417.89–1,811.09; n=30)</td><td>1.0 (0.5–8.4; n=30)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>30</td><td>78.12 (72.14–85.93; n=30)</td><td>1,686.42 (1,474.34–1,827.01; n=30)</td><td>1.1 (0.5–10.0; n=30)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q8) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>30</td><td>66.29 (61.44–73.14; n=30)</td><td>1,315.93 (1,103.99–1,403.15; n=30)</td><td>1.5 (0.6–8.9; n=30)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b-q4-ud" data-hb-tier="medium"><td>Qwen4 (35B-A3B, unsloth Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>30</td><td>82.95 (69.23–92.01; n=30)</td><td>1,563.28 (1,305.66–1,680.81; n=30)</td><td>1.0 (0.5–8.4; n=30)</td><td>—</td><td>—</td></tr>
</tbody></table>
<h6>Artifact reviews</h6>
<p>Advisory means out of 10, with eligible artifact counts. Rubrics are separate and are not a combined model score. A dash means no eligible artifact was scored under that rubric. Missing artifacts have no score; excluded reviews do not enter these means. Not applicable means the task had no applicable qualitative rubric. Judge: anthropic-cli/claude-sonnet-5-5. Review identity and limitations are recorded with the evaluation.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">craftbook-api-contract-review</th><th scope="col">craftbook-bug-fix-tdd/work-record</th><th scope="col">craftbook-code-review</th><th scope="col">craftbook-codemod-sweep/work-record</th><th scope="col">craftbook-deep-security-review</th><th scope="col">craftbook-refactor-module/work-record</th><th scope="col">No artifact</th><th scope="col">Excluded reviews</th><th scope="col">Not applicable</th></tr></thead><tbody>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q2) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>7.50/10 (3 pieces)</td><td>7.23/10 (3 pieces)</td><td>7.50/10 (3 pieces)</td><td>7.00/10 (3 pieces)</td><td>6.53/10 (3 pieces)</td><td>7.10/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q3) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>7.50/10 (3 pieces)</td><td>7.30/10 (3 pieces)</td><td>7.50/10 (3 pieces)</td><td>7.20/10 (3 pieces)</td><td>6.00/10 (3 pieces)</td><td>7.57/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>7.50/10 (3 pieces)</td><td>7.20/10 (3 pieces)</td><td>7.50/10 (3 pieces)</td><td>7.20/10 (3 pieces)</td><td>6.47/10 (3 pieces)</td><td>7.67/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q8) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>7.17/10 (3 pieces)</td><td>7.30/10 (3 pieces)</td><td>7.83/10 (3 pieces)</td><td>6.57/10 (3 pieces)</td><td>6.43/10 (3 pieces)</td><td>7.53/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
<tr data-hb-model="qwen4-35b-a3b-q4-ud" data-hb-tier="medium"><td>Qwen4 (35B-A3B, unsloth Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>7.17/10 (3 pieces)</td><td>7.57/10 (3 pieces)</td><td>7.67/10 (3 pieces)</td><td>6.90/10 (3 pieces)</td><td>6.23/10 (3 pieces)</td><td>6.57/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
</tbody></table>
<p class="hb-scorecard-taskcount">Tasks in this set: 10.</p>
</div>
<div class="hb-scorecard-suite" data-hb-suite="complex-work">
<h5 class="hb-scorecard-suite-title">Complex workflows</h5>
<table><thead><tr><th>Model</th><th>Size</th><th>Tasks passed</th><th>Context</th></tr></thead><tbody><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q8) · MTP (kv: f16)</td><td>35B</td><td>26/27 (96%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q2) · MTP (kv: f16)</td><td>35B</td><td>24/27 (89%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q3) · MTP (kv: f16)</td><td>35B</td><td>24/27 (89%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q4) · MTP (kv: f16)</td><td>35B</td><td>24/27 (89%)</td><td>256K</td></tr><tr data-hb-model="qwen4-35b-a3b-q4-ud" data-hb-tier="medium"><td>Qwen4 (35B-A3B, unsloth Q4) · MTP (kv: f16)</td><td>35B</td><td>23/27 (85%)</td><td>256K</td></tr></tbody></table>
<h6>Task performance</h6>
<p>Task measurements include failures within each stated period or comparison subset. Measurement methods and exclusions are stated in period labels and round notes. Values are per-trial medians (minimum–maximum; sample count), not admission probes. Wall time includes tools. System RSS and GPU memory are separate peak measurements; do not add their medians. Periods remain separate because hardware performance can change.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">Trials</th><th scope="col">Output (tok/s)</th><th scope="col">Prefill (tok/s)</th><th scope="col">Wall time (min)</th><th scope="col">Peak system RSS (GiB)</th><th scope="col">Peak GPU memory (GiB)</th></tr></thead><tbody>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q8) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>27</td><td>64.37 (60.08–69.96; n=27)</td><td>1,317.79 (1,147.15–1,416.59; n=27)</td><td>5.7 (0.8–27.6; n=27)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q2) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>27</td><td>90.67 (80.86–99.78; n=27)</td><td>1,690.56 (1,384.56–1,820.55; n=27)</td><td>4.4 (0.5–31.8; n=27)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q3) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>27</td><td>83.67 (78.64–95.83; n=27)</td><td>1,673.43 (1,363.26–1,784.01; n=27)</td><td>4.6 (0.6–28.1; n=27)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>27</td><td>76.53 (66.97–83.77; n=27)</td><td>1,673.41 (1,529.49–1,796.69; n=27)</td><td>4.5 (0.6–12.0; n=27)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen4-35b-a3b-q4-ud" data-hb-tier="medium"><td>Qwen4 (35B-A3B, unsloth Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>27</td><td>80.35 (73.01–89.27; n=27)</td><td>1,588.82 (1,398.75–1,721.24; n=27)</td><td>4.7 (0.6–42.3; n=27)</td><td>—</td><td>—</td></tr>
</tbody></table>
<h6>Artifact reviews</h6>
<p>Advisory means out of 10, with eligible artifact counts. Rubrics are separate and are not a combined model score. A dash means no eligible artifact was scored under that rubric. Missing artifacts have no score; excluded reviews do not enter these means. Not applicable means the task had no applicable qualitative rubric. Judge: anthropic-cli/claude-sonnet-5-5. Review identity and limitations are recorded with the evaluation.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">craftbook-invoice-run</th><th scope="col">No artifact</th><th scope="col">Excluded reviews</th><th scope="col">Not applicable</th></tr></thead><tbody>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q8) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>6.20/10 (3 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q2) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>6.00/10 (3 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q3) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>5.93/10 (3 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
<tr data-hb-model="qwen4-35b-a3b" data-hb-tier="medium"><td>Qwen4 (35B-A3B, Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>6.13/10 (3 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
<tr data-hb-model="qwen4-35b-a3b-q4-ud" data-hb-tier="medium"><td>Qwen4 (35B-A3B, unsloth Q4) · MTP</td><td>Native 0.1.66 · CUDA · MTP · all attempts</td><td>5.73/10 (3 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
</tbody></table>
<p class="hb-scorecard-taskcount">Tasks in this set: 9.</p>
</div>
</div>

## December 9–10 DGX Spark, Qwen4 35B-A3B at five sizes

This round asked how much Qwen4 35B-A3B loses when it is squeezed smaller. Five
builds of the same model ran the same work on a DGX Spark (NVIDIA GB10, Linux)
with native 0.1.66 (llama.cpp v1.1.1 on CUDA):

- unsloth's 2-bit and 3-bit builds;
- the catalog's 4-bit build from ggml-org;
- unsloth's 4-bit build, for comparison (it is not in the catalog);
- ggml-org's 8-bit build.

Each build ran every scenario in the four task sets three times at its catalog
settings, all with MTP speculation: **645 trials**.

**Size made no measurable difference to the work.** The 4-bit build passed 125
of 129, the 2-bit 123, the 3-bit 124, unsloth's 4-bit 122 and the 8-bit 125.
Claude Sonnet 5.5 reviewed their work within 0.17 points of each other (6.77 to
6.94), and the 8-bit was not reviewed higher than the 4-bit. None of the
differences is large enough to call. These task sets are close to their ceiling
for this model, so a small loss could hide in the pass rate. The reviews are the
finer measure, and they show none either.

**Smaller is faster and lighter.** Paired scenario by scenario, the 2-bit build
writes 19% faster than the 4-bit, the 3-bit 11% faster, and the 8-bit 15%
slower. The model's weights take 15.7 GB of memory at 2 bits, 18.9 at 3, 21.4 at
4 and 37.5 at 8. The 8-bit's trials took 22% longer. The 2-bit's trials took as
long as the 4-bit's, because it wrote and read about an eighth more along the way.

**unsloth's 4-bit build is not a better 4-bit.** It passed three fewer trials
and was reviewed a little lower than the catalog's. Neither gap is significant.
It is larger to download and holds 2.7 GB more memory, so the catalog keeps
ggml-org's build.

**Every build drafted with MTP**, which made writing 1.5 to 1.8 times faster in
the setup tests. The catalog's 4-bit build finished all its work in 5.2 hours here,
against 8.7 hours without a drafter in the [December 4 round](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/).
The grading changed between the two rounds, so that comparison is only a rough
guide.

Of 26 failed trials, most were in writing craftbooks that fan out or carry a
gate script, the same weak spot as before, and every build had some. Six were
slide decks that cited their source on every slide, but not in the form the
check reads. Nothing was regraded, repeated or set aside. Three engineering
books run as a single outcome and leave no notes to review, so Claude reviewed
each one's record of tool calls, test runs and edits instead. Memory is left
out of the table because this machine's shared memory is invisible to the
per-process measurement. The download notes give each build's memory.

Download the [scorecard data](https://gezel.com/docs/assets/scorecards/2026-12-09-spark-qwen4-sizes/scorecard.json),
[full results with judging and performance](https://gezel.com/docs/assets/scorecards/2026-12-09-spark-qwen4-sizes/scorecard-details.json),
[paired analysis](https://gezel.com/docs/assets/scorecards/2026-12-09-spark-qwen4-sizes/paired-analysis.json),
[work-record reviews](https://gezel.com/docs/assets/scorecards/2026-12-09-spark-qwen4-sizes/judging/work-record-reviews.json),
[reviewed report](https://gezel.com/docs/assets/scorecards/2026-12-09-spark-qwen4-sizes/report.md),
and [all trials](https://gezel.com/docs/assets/scorecards/2026-12-09-spark-qwen4-sizes/trials.csv).
[Download notes](https://gezel.com/docs/assets/scorecards/2026-12-09-spark-qwen4-sizes/README.md)
explain the design, the checks and how to reproduce the data.
