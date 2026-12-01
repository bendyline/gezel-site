# 2026-11-27 · DGX Spark Class

A model scorecard round on Arm Cortex-X925 + Cortex-A725 (20 cores) · NVIDIA GB10 · 122 GB: 2 models across 4 task sets. Every round is listed in the [model scorecard](https://gezel.com/docs/model-scorecard/), with its results side by side in one table.

<div class="hb-scorecard-round hb-scorecard-round-page">
<p class="hb-scorecard-stamp"><strong>Arm Cortex-X925 + Cortex-A725 (20 cores) · NVIDIA GB10 · 122 GB · llama-cpp · 3 trials per task · 2026-11-27 · gezel f6fe5ac2 · catalog 0.3.14 + Inkling 2 Mini draft entry</strong></p>
<p class="hb-scorecard-round-note">Inkling 2 Mini (26B NVFP4, DSpark drafter) against Qwen 3.8 27B Q4 (DFlash2 drafter) on a DGX Spark (NVIDIA GB10, Linux) with native 0.1.65: llama.cpp v1.1.0 (build 12774) on CUDA 13.0. Each model ran every scenario three times, at its catalog settings except one: the test harness capped every llama.cpp micro-batch at 512, which raised Inkling's catalog value of 128. 258 trials ran November 27–29, 2026. None was repeated, replaced or set aside, except that Inkling's first round-1 core and productivity runs (21 of 24 passed) were re-run after a Gezel fix to its reasoning on single-action turns, so that every Inkling trial ran the same code. Qwen passed 124 of 129 and Inkling 116. Inkling matched Qwen on core and productivity and was reviewed higher on the three games, but passed 18 of 27 complex workflows to Qwen's 26 and was reviewed lower on engineering work (−0.88 points). It decoded faster (43.72 against 37.01 tokens a second, engine-log medians) but read prompts at half Qwen's speed. Memory is not shown: the GB10 shares its memory with the GPU in a way the measurement cannot see. Artifact reviews are by Claude Sonnet 5.5, one column per rubric.</p>
<p class="hb-scorecard-memory-note">Memory isn't shown for this round. This machine's graphics chip shares the computer's memory in a way our measurement can't see, so the number would read far below what the model really uses.</p>
<div class="hb-scorecard-suite" data-hb-suite="core">
<h5 class="hb-scorecard-suite-title">General capability</h5>
<table><thead><tr><th>Model</th><th>Size</th><th>Tasks passed</th><th>Context</th></tr></thead><tbody><tr data-hb-model="inkling2-mini-26b-nvfp4" data-hb-tier="medium"><td>Inkling 2 Mini (26B, NVFP4) · DSpark (kv: f16)</td><td>26B</td><td>33/33 (100%)</td><td>256K</td></tr><tr data-hb-model="qwen3.8-27b" data-hb-tier="medium"><td>Qwen 3.8 (27B, Q4) · DFlash2 (kv: f16)</td><td>27B</td><td>32/33 (97%)</td><td>256K</td></tr></tbody></table>
<h6>Task performance</h6>
<p>Task measurements include failures within each stated period or comparison subset. Measurement methods and exclusions are stated in period labels and round notes. Values are per-trial medians (minimum–maximum; sample count), not admission probes. Wall time includes tools. System RSS and GPU memory are separate peak measurements; do not add their medians. Periods remain separate because hardware performance can change.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">Trials</th><th scope="col">Output (tok/s)</th><th scope="col">Prefill (tok/s)</th><th scope="col">Wall time (min)</th><th scope="col">Peak system RSS (GiB)</th><th scope="col">Peak GPU memory (GiB)</th></tr></thead><tbody>
<tr data-hb-model="inkling2-mini-26b-nvfp4" data-hb-tier="medium"><td>Inkling 2 Mini (26B, NVFP4) · DSpark</td><td>Native 0.1.65 · CUDA · DSpark · all attempts</td><td>33</td><td>46.21 (39.16–52.15; n=33)</td><td>454.89 (379.74–507.49; n=33)</td><td>2.1 (0.8–12.3; n=33)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen3.8-27b" data-hb-tier="medium"><td>Qwen 3.8 (27B, Q4) · DFlash2</td><td>Native 0.1.65 · CUDA · DFlash2 · all attempts</td><td>33</td><td>39.89 (26.62–49.79; n=33)</td><td>841.44 (682.74–895.17; n=33)</td><td>1.6 (0.5–9.0; n=33)</td><td>—</td><td>—</td></tr>
</tbody></table>
<h6>Artifact reviews</h6>
<p>Advisory means out of 10, with eligible artifact counts. Rubrics are separate and are not a combined model score. A dash means no eligible artifact was scored under that rubric. Missing artifacts have no score; excluded reviews do not enter these means. Not applicable means the task had no applicable qualitative rubric. Judge: anthropic-cli/claude-sonnet-5-5. Review identity and limitations are recorded with the evaluation.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">HTML quality</th><th scope="col">No artifact</th><th scope="col">Excluded reviews</th><th scope="col">Not applicable</th></tr></thead><tbody>
<tr data-hb-model="inkling2-mini-26b-nvfp4" data-hb-tier="medium"><td>Inkling 2 Mini (26B, NVFP4) · DSpark</td><td>Native 0.1.65 · CUDA · DSpark · all attempts</td><td>6.92/10 (9 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
<tr data-hb-model="qwen3.8-27b" data-hb-tier="medium"><td>Qwen 3.8 (27B, Q4) · DFlash2</td><td>Native 0.1.65 · CUDA · DFlash2 · all attempts</td><td>6.29/10 (9 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
</tbody></table>
<p class="hb-scorecard-taskcount">Tasks in this set: 11.</p>
</div>
<div class="hb-scorecard-suite" data-hb-suite="productivity">
<h5 class="hb-scorecard-suite-title">Office and knowledge work</h5>
<table><thead><tr><th>Model</th><th>Size</th><th>Tasks passed</th><th>Context</th></tr></thead><tbody><tr data-hb-model="inkling2-mini-26b-nvfp4" data-hb-tier="medium"><td>Inkling 2 Mini (26B, NVFP4) · DSpark (kv: f16)</td><td>26B</td><td>37/39 (95%)</td><td>256K</td></tr><tr data-hb-model="qwen3.8-27b" data-hb-tier="medium"><td>Qwen 3.8 (27B, Q4) · DFlash2 (kv: f16)</td><td>27B</td><td>37/39 (95%)</td><td>256K</td></tr></tbody></table>
<h6>Task performance</h6>
<p>Task measurements include failures within each stated period or comparison subset. Measurement methods and exclusions are stated in period labels and round notes. Values are per-trial medians (minimum–maximum; sample count), not admission probes. Wall time includes tools. System RSS and GPU memory are separate peak measurements; do not add their medians. Periods remain separate because hardware performance can change.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">Trials</th><th scope="col">Output (tok/s)</th><th scope="col">Prefill (tok/s)</th><th scope="col">Wall time (min)</th><th scope="col">Peak system RSS (GiB)</th><th scope="col">Peak GPU memory (GiB)</th></tr></thead><tbody>
<tr data-hb-model="inkling2-mini-26b-nvfp4" data-hb-tier="medium"><td>Inkling 2 Mini (26B, NVFP4) · DSpark</td><td>Native 0.1.65 · CUDA · DSpark · all attempts</td><td>39</td><td>43.74 (36.50–49.21; n=39)</td><td>441.14 (271.23–496.02; n=39)</td><td>3.8 (1.3–60.2; n=39)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="qwen3.8-27b" data-hb-tier="medium"><td>Qwen 3.8 (27B, Q4) · DFlash2</td><td>Native 0.1.65 · CUDA · DFlash2 · all attempts</td><td>39</td><td>38.68 (28.21–47.99; n=39)</td><td>839.43 (724.73–879.32; n=39)</td><td>3.8 (1.1–13.5; n=39)</td><td>—</td><td>—</td></tr>
</tbody></table>
<h6>Artifact reviews</h6>
<p>Advisory means out of 10, with eligible artifact counts. Rubrics are separate and are not a combined model score. A dash means no eligible artifact was scored under that rubric. Missing artifacts have no score; excluded reviews do not enter these means. Not applicable means the task had no applicable qualitative rubric. Judge: anthropic-cli/claude-sonnet-5-5. Review identity and limitations are recorded with the evaluation.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">craftbook-ab-test-readout</th><th scope="col">craftbook-annotated-bibliography</th><th scope="col">craftbook-powerpoint-deck</th><th scope="col">craftbook-research-to-document</th><th scope="col">craftbook-spreadsheet-model</th><th scope="col">craftbook-week-plan</th><th scope="col">docblocks-theme-roundtrip</th><th scope="col">meeting-followup</th><th scope="col">wikipedia-research-brief</th><th scope="col">No artifact</th><th scope="col">Excluded reviews</th><th scope="col">Not applicable</th></tr></thead><tbody>
<tr data-hb-model="inkling2-mini-26b-nvfp4" data-hb-tier="medium"><td>Inkling 2 Mini (26B, NVFP4) · DSpark</td><td>Native 0.1.65 · CUDA · DSpark · all attempts</td><td>8.10/10 (3 pieces)</td><td>6.77/10 (3 pieces)</td><td>6.03/10 (3 pieces)</td><td>8.23/10 (3 pieces)</td><td>6.00/10 (3 pieces)</td><td>6.00/10 (3 pieces)</td><td>6.00/10 (3 pieces)</td><td>6.43/10 (3 pieces)</td><td>6.67/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
<tr data-hb-model="qwen3.8-27b" data-hb-tier="medium"><td>Qwen 3.8 (27B, Q4) · DFlash2</td><td>Native 0.1.65 · CUDA · DFlash2 · all attempts</td><td>8.57/10 (3 pieces)</td><td>6.37/10 (3 pieces)</td><td>5.53/10 (3 pieces)</td><td>8.20/10 (3 pieces)</td><td>6.67/10 (3 pieces)</td><td>6.37/10 (3 pieces)</td><td>6.10/10 (3 pieces)</td><td>6.70/10 (3 pieces)</td><td>6.87/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
</tbody></table>
<p class="hb-scorecard-taskcount">Tasks in this set: 13.</p>
</div>
<div class="hb-scorecard-suite" data-hb-suite="developer">
<h5 class="hb-scorecard-suite-title">Engineering work</h5>
<table><thead><tr><th>Model</th><th>Size</th><th>Tasks passed</th><th>Context</th></tr></thead><tbody><tr data-hb-model="qwen3.8-27b" data-hb-tier="medium"><td>Qwen 3.8 (27B, Q4) · DFlash2 (kv: f16)</td><td>27B</td><td>29/30 (97%)</td><td>256K</td></tr><tr data-hb-model="inkling2-mini-26b-nvfp4" data-hb-tier="medium"><td>Inkling 2 Mini (26B, NVFP4) · DSpark (kv: f16)</td><td>26B</td><td>28/30 (93%)</td><td>256K</td></tr></tbody></table>
<h6>Task performance</h6>
<p>Task measurements include failures within each stated period or comparison subset. Measurement methods and exclusions are stated in period labels and round notes. Values are per-trial medians (minimum–maximum; sample count), not admission probes. Wall time includes tools. System RSS and GPU memory are separate peak measurements; do not add their medians. Periods remain separate because hardware performance can change.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">Trials</th><th scope="col">Output (tok/s)</th><th scope="col">Prefill (tok/s)</th><th scope="col">Wall time (min)</th><th scope="col">Peak system RSS (GiB)</th><th scope="col">Peak GPU memory (GiB)</th></tr></thead><tbody>
<tr data-hb-model="qwen3.8-27b" data-hb-tier="medium"><td>Qwen 3.8 (27B, Q4) · DFlash2</td><td>Native 0.1.65 · CUDA · DFlash2 · all attempts</td><td>30</td><td>36.90 (32.54–47.31; n=30)</td><td>843.99 (629.28–902.06; n=30)</td><td>5.4 (0.6–25.8; n=30)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="inkling2-mini-26b-nvfp4" data-hb-tier="medium"><td>Inkling 2 Mini (26B, NVFP4) · DSpark</td><td>Native 0.1.65 · CUDA · DSpark · all attempts</td><td>30</td><td>43.33 (27.19–48.22; n=30)</td><td>408.83 (142.34–474.53; n=30)</td><td>5.8 (1.0–31.7; n=30)</td><td>—</td><td>—</td></tr>
</tbody></table>
<h6>Artifact reviews</h6>
<p>Advisory means out of 10, with eligible artifact counts. Rubrics are separate and are not a combined model score. A dash means no eligible artifact was scored under that rubric. Missing artifacts have no score; excluded reviews do not enter these means. Not applicable means the task had no applicable qualitative rubric. Judge: anthropic-cli/claude-sonnet-5-5. Review identity and limitations are recorded with the evaluation.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">craftbook-api-contract-review</th><th scope="col">craftbook-bug-fix-tdd</th><th scope="col">craftbook-code-review</th><th scope="col">craftbook-codemod-sweep</th><th scope="col">craftbook-deep-security-review</th><th scope="col">craftbook-refactor-module</th><th scope="col">No artifact</th><th scope="col">Excluded reviews</th><th scope="col">Not applicable</th></tr></thead><tbody>
<tr data-hb-model="qwen3.8-27b" data-hb-tier="medium"><td>Qwen 3.8 (27B, Q4) · DFlash2</td><td>Native 0.1.65 · CUDA · DFlash2 · all attempts</td><td>7.17/10 (3 pieces)</td><td>6.33/10 (3 pieces)</td><td>7.17/10 (3 pieces)</td><td>6.77/10 (3 pieces)</td><td>6.87/10 (3 pieces)</td><td>6.20/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
<tr data-hb-model="inkling2-mini-26b-nvfp4" data-hb-tier="medium"><td>Inkling 2 Mini (26B, NVFP4) · DSpark</td><td>Native 0.1.65 · CUDA · DSpark · all attempts</td><td>6.83/10 (3 pieces)</td><td>5.47/10 (3 pieces)</td><td>6.67/10 (3 pieces)</td><td>5.37/10 (3 pieces)</td><td>5.77/10 (3 pieces)</td><td>5.13/10 (3 pieces)</td><td>0</td><td>0</td><td>12</td></tr>
</tbody></table>
<p class="hb-scorecard-taskcount">Tasks in this set: 10.</p>
</div>
<div class="hb-scorecard-suite" data-hb-suite="complex-work">
<h5 class="hb-scorecard-suite-title">Complex workflows</h5>
<table><thead><tr><th>Model</th><th>Size</th><th>Tasks passed</th><th>Context</th></tr></thead><tbody><tr data-hb-model="qwen3.8-27b" data-hb-tier="medium"><td>Qwen 3.8 (27B, Q4) · DFlash2 (kv: f16)</td><td>27B</td><td>26/27 (96%)</td><td>256K</td></tr><tr data-hb-model="inkling2-mini-26b-nvfp4" data-hb-tier="medium"><td>Inkling 2 Mini (26B, NVFP4) · DSpark (kv: f16)</td><td>26B</td><td>18/27 (67%)</td><td>256K</td></tr></tbody></table>
<h6>Task performance</h6>
<p>Task measurements include failures within each stated period or comparison subset. Measurement methods and exclusions are stated in period labels and round notes. Values are per-trial medians (minimum–maximum; sample count), not admission probes. Wall time includes tools. System RSS and GPU memory are separate peak measurements; do not add their medians. Periods remain separate because hardware performance can change.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">Trials</th><th scope="col">Output (tok/s)</th><th scope="col">Prefill (tok/s)</th><th scope="col">Wall time (min)</th><th scope="col">Peak system RSS (GiB)</th><th scope="col">Peak GPU memory (GiB)</th></tr></thead><tbody>
<tr data-hb-model="qwen3.8-27b" data-hb-tier="medium"><td>Qwen 3.8 (27B, Q4) · DFlash2</td><td>Native 0.1.65 · CUDA · DFlash2 · all attempts</td><td>27</td><td>32.71 (27.24–42.51; n=27)</td><td>801.00 (647.58–878.02; n=27)</td><td>18.1 (0.8–165.8; n=27)</td><td>—</td><td>—</td></tr>
<tr data-hb-model="inkling2-mini-26b-nvfp4" data-hb-tier="medium"><td>Inkling 2 Mini (26B, NVFP4) · DSpark</td><td>Native 0.1.65 · CUDA · DSpark · all attempts</td><td>27</td><td>40.21 (32.35–47.62; n=27)</td><td>346.88 (202.46–436.07; n=27)</td><td>21.8 (1.1–88.0; n=27)</td><td>—</td><td>—</td></tr>
</tbody></table>
<h6>Artifact reviews</h6>
<p>Advisory means out of 10, with eligible artifact counts. Rubrics are separate and are not a combined model score. A dash means no eligible artifact was scored under that rubric. Missing artifacts have no score; excluded reviews do not enter these means. Not applicable means the task had no applicable qualitative rubric. Judge: anthropic-cli/claude-sonnet-5-5. Review identity and limitations are recorded with the evaluation.</p>
<table><thead><tr><th scope="col">Model</th><th scope="col">Period</th><th scope="col">craftbook-invoice-run</th><th scope="col">No artifact</th><th scope="col">Excluded reviews</th><th scope="col">Not applicable</th></tr></thead><tbody>
<tr data-hb-model="qwen3.8-27b" data-hb-tier="medium"><td>Qwen 3.8 (27B, Q4) · DFlash2</td><td>Native 0.1.65 · CUDA · DFlash2 · all attempts</td><td>4.93/10 (3 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
<tr data-hb-model="inkling2-mini-26b-nvfp4" data-hb-tier="medium"><td>Inkling 2 Mini (26B, NVFP4) · DSpark</td><td>Native 0.1.65 · CUDA · DSpark · all attempts</td><td>5.47/10 (3 pieces)</td><td>0</td><td>0</td><td>24</td></tr>
</tbody></table>
<p class="hb-scorecard-taskcount">Tasks in this set: 9.</p>
</div>
</div>

## November 27–29 DGX Spark, Inkling 2 Mini against Qwen 3.8 27B

This round compared a new model, Thinking Machines Lab's Inkling 2 Mini,
with Qwen 3.8 27B, the strongest model we run on this machine. Both ran on
a DGX Spark (NVIDIA GB10, Linux) with native 0.1.65 (llama.cpp v1.1.0 on
CUDA), each with its own drafter for speculative decoding. Each ran every
scenario in the four task sets three times: **258 trials**.

**Qwen is still ahead, by a margin too small to call certain.** Qwen passed
124 of 129 and Inkling 116. Claude Sonnet 5.5 reviewed 114 artifacts, and
the means were 6.61 for Qwen and 6.41 for Inkling. Neither difference is
significant over all scenarios. The task sets tell a clearer story. The two
models tie on general capability and on office and knowledge work, and
Inkling's games were reviewed higher. Inkling fell behind on complex
workflows, passing 18 of 27 to Qwen's 26: each of those failures was the
model looping on a recipe or stalling, never a crash. All six
reviewed engineering tasks also scored lower for Inkling, by 0.88 points
on average.

**Inkling writes faster but reads slower.** It wrote 43.7 tokens a second
to Qwen's 37.0, but read prompts at half Qwen's speed (421 against 832). So
it was not faster in practice. On three of the four task sets it took 11.2
hours to Qwen's 8.6.

Read Inkling's rows with two things in mind. The test harness ran it with
a larger working batch than its catalog setting, which uses more memory but
barely changes speed. And its first core and office runs were repeated
after a Gezel fix to how it reasons before a single tool call, so that all
of its trials ran the same code. Memory is left out because this machine's
shared memory is invisible to the measurement.

Download the [scorecard data](https://gezel.com/docs/assets/scorecards/2026-11-27-spark-inkling-qwen/scorecard.json),
[full results with judging and performance](https://gezel.com/docs/assets/scorecards/2026-11-27-spark-inkling-qwen/scorecard-details.json),
[paired analysis](https://gezel.com/docs/assets/scorecards/2026-11-27-spark-inkling-qwen/paired-analysis.json),
[reviewed report](https://gezel.com/docs/assets/scorecards/2026-11-27-spark-inkling-qwen/report.md),
and [all trials](https://gezel.com/docs/assets/scorecards/2026-11-27-spark-inkling-qwen/trials.csv).
[Download notes](https://gezel.com/docs/assets/scorecards/2026-11-27-spark-inkling-qwen/README.md)
explain the design, the checks and how to reproduce the data.
