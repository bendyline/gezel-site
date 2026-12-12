# Qwen 3.8 Flash Next (180B-A6B, 4-bit)

Qwen's experimental preview of the architecture behind Qwen4: a 125B-parameter MoE with 6B active per token, plus a 51B n-gram embedding table. Gezel offers the 94 GB Unsloth UD-IQ4_XS split GGUF for llama.cpp.

| At a glance | |
| --- | --- |
| Made by | Qwen |
| Download size | 93.7 GB |
| Parameters | 180B |
| Quantization | UD-IQ4_XS |
| Context window | 262K tokens |
| Uses tools | Yes |
| Best for | Everyday work |
| Runs on | llama.cpp |
| License | Qwen Community 1.0 |
| Added to the catalog | 2026-12-03 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Every [scorecard](https://gezel.com/docs/model-scorecard/) round that ran this model or another build of it, newest first. Each round is one machine, one day, one version of Gezel and one version of the tests, so **rounds are not comparable with each other**: a change to any of those can move a score without the model changing. Where a task ran fewer than three times, the result is a count rather than a percentage. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what each set contains.

| Round | Build | Task set | Passed | Output speed | Prefill speed |
| --- | --- | --- | --- | --- | --- |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | qwen3.8-flash-next-iq4 · llama.cpp | General capability | 33/33 (100%) | 29.6 tok/s | 749.3 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | qwen3.8-flash-next-iq4 · llama.cpp | Office and knowledge work | 33/39 (85%) | 29.1 tok/s | 737.0 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | qwen3.8-flash-next-iq4 · llama.cpp | Engineering work | 28/30 (93%) | 29.4 tok/s | 752.3 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | qwen3.8-flash-next-iq4 · llama.cpp | Complex workflows | 22/27 (81%) | 29.1 tok/s | 740.3 tok/s |
| [2026-09-18 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-09-18-dgx-spark-class/) | qwen3.8-flash-next-iq4 · llama.cpp | General capability | 31/33 (94%) | 25.8 tok/s | 480.0 tok/s |
| [2026-09-18 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-09-18-dgx-spark-class/) | qwen3.8-flash-next-q2 · DwarfStar | General capability | 32/33 (97%) | 27.1 tok/s | 433.0 tok/s |
| [2026-09-08 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-09-07-dgx-spark-class/) | qwen3.8-flash-next-iq4 · llama.cpp | General capability | 33/33 (100%) | 24.5 tok/s | 380.0 tok/s |
| [2026-09-08 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-09-07-dgx-spark-class/) | qwen3.8-flash-next-iq4 · llama.cpp | Office and knowledge work | 35/39 (90%) | 24.5 tok/s | 380.0 tok/s |
| [2026-09-08 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-09-07-dgx-spark-class/) | qwen3.8-flash-next-iq4 · llama.cpp | Engineering work | 15/26 (58%) | 24.3 tok/s | 420.0 tok/s |
| [2026-09-08 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-09-07-dgx-spark-class/) | qwen3.8-flash-next-iq4 · llama.cpp | Complex workflows | 16/27 (59%) | 24.3 tok/s | 416.0 tok/s |

## Docbench

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-12-09 on llama.cpp: **86** (95% range 84–87, band 1). DocBlocks could use 99% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 83 | 78–87 |
| Writing new content | 91 | 88–93 |
| Diagrams and illustrations | 88 | 86–89 |
| Presentations | 89 | 87–92 |
| Study aids | 76 | 73–79 |
| Narration cleanup | 89 | 85–94 |

In general review it found, per document, 3.0 small fixes, 2.5 moderate changes and 2.0 substantial ones, and added 0.5 trivial and 0.5 wrong suggestions.

Earlier results for this build, measured before the one above under their own round’s tests, reviewer and Gezel version:

- 2026-12-06, pack 0.5.0: 83

[The model’s own page](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
