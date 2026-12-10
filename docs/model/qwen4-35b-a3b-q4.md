# Qwen4 (35B-A3B, Q4)

Qwen's first open Qwen4 model: a mixture-of-experts with 35B parameters and 3B active per token, built for long agentic work, coding and documents. It also carries a 20B n-gram table that llama.cpp reads from disk as needed, so about 21 GB of the 33 GB Q4_K_M download stays in memory; on a Mac the MLX build keeps all of its 35 GB in memory. Its context cache is small, about 1.4 GB at 64K tokens in FP16. Reads images and video, calls tools, has four reasoning levels, and handles 1M tokens natively.

| At a glance | |
| --- | --- |
| Made by | Qwen |
| Download size | 32.9 GB |
| Parameters | 35B |
| Quantization | Q4_K_M |
| Context window | 262K tokens |
| Uses tools | Yes |
| Best for | Everyday work |
| Runs on | llama.cpp, MLX |
| License | Apache 2.0 |
| Added to the catalog | 2026-12-04 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Every [scorecard](https://gezel.com/docs/model-scorecard/) round that ran this model or another build of it, newest first. Each round is one machine, one day, one version of Gezel and one version of the tests, so **rounds are not comparable with each other**: a change to any of those can move a score without the model changing. Where a task ran fewer than three times, the result is a count rather than a percentage. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what each set contains.

| Round | Build | Task set | Passed | Output speed | Prefill speed |
| --- | --- | --- | --- | --- | --- |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | qwen4-35b-a3b-q4 · llama.cpp | General capability | 33/33 (100%) | 52.4 tok/s | 1904.5 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | qwen4-35b-a3b-q4 · llama.cpp | Office and knowledge work | 39/39 (100%) | 52.1 tok/s | 1863.4 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | qwen4-35b-a3b-q4 · llama.cpp | Engineering work | 29/30 (97%) | 52.1 tok/s | 1870.4 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | qwen4-35b-a3b-q4 · llama.cpp | Complex workflows | 23/27 (85%) | 51.7 tok/s | 1838.2 tok/s |

## Docbench

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-12-06 on llama.cpp: **80** (95% range 77–83, band 2). DocBlocks could use 99% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 63 | 53–73 |
| Writing new content | 88 | 85–91 |
| Diagrams and illustrations | 87 | 85–89 |
| Presentations | 87 | 83–90 |
| Study aids | 78 | 74–81 |
| Narration cleanup | 93 | 91–95 |

In general review it found, per document, 3.0 small fixes, 2.0 moderate changes and 0.0 substantial ones, and added 1.0 trivial and 0.0 wrong suggestions.

[The model’s own page](https://huggingface.co/Qwen/Qwen4-35B-A3B) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
