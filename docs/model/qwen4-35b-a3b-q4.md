# Qwen4 (35B-A3B, Q4)

Qwen's first open Qwen4 model: a mixture-of-experts with 35B parameters and 3B active per token, built for long agentic work, coding and documents. It also carries a 20B n-gram table that llama.cpp reads from disk as needed, so about 20 GB of the 31 GB Q4_K_M download stays in memory; on a Mac the MLX build keeps all of its 33 GB in memory. Its context cache is small, about 1.7 GB at 64K tokens in FP16. Reads images and video, calls tools, has four reasoning levels, and handles 1M tokens natively.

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
| Added to the catalog | 2026-12-09 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Every [scorecard](https://gezel.com/docs/model-scorecard/) round that ran this model or another build of it, newest first. Each round is one machine, one day, one version of Gezel and one version of the tests, so **rounds are not comparable with each other**: a change to any of those can move a score without the model changing. Where a task ran fewer than three times, the result is a count rather than a percentage. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what each set contains.

| Round | Build | Task set | Passed | Output speed | Prefill speed |
| --- | --- | --- | --- | --- | --- |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q2 · llama.cpp | General capability | 33/33 (100%) | 97.7 tok/s | 1703.8 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q3 · llama.cpp | General capability | 33/33 (100%) | 92.6 tok/s | 1713.2 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q4 · llama.cpp | General capability | 33/33 (100%) | 82.8 tok/s | 1713.4 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q8 · llama.cpp | General capability | 33/33 (100%) | 69.6 tok/s | 1346.3 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q2 · llama.cpp | Office and knowledge work | 36/39 (92%) | 90.8 tok/s | 1685.6 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q3 · llama.cpp | Office and knowledge work | 37/39 (95%) | 84.7 tok/s | 1681.1 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q4 · llama.cpp | Office and knowledge work | 38/39 (97%) | 77.9 tok/s | 1683.9 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q8 · llama.cpp | Office and knowledge work | 36/39 (92%) | 65.8 tok/s | 1345.2 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q2 · llama.cpp | Engineering work | 30/30 (100%) | 94.2 tok/s | 1643.9 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q3 · llama.cpp | Engineering work | 30/30 (100%) | 86.9 tok/s | 1653.8 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q4 · llama.cpp | Engineering work | 30/30 (100%) | 78.1 tok/s | 1686.4 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q8 · llama.cpp | Engineering work | 30/30 (100%) | 66.3 tok/s | 1315.9 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q2 · llama.cpp | Complex workflows | 24/27 (89%) | 90.7 tok/s | 1690.6 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q3 · llama.cpp | Complex workflows | 24/27 (89%) | 83.7 tok/s | 1673.4 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q4 · llama.cpp | Complex workflows | 24/27 (89%) | 76.5 tok/s | 1673.4 tok/s |
| [2026-12-09 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-09-spark-qwen4-sizes/) | qwen4-35b-a3b-q8 · llama.cpp | Complex workflows | 26/27 (96%) | 64.4 tok/s | 1317.8 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | qwen4-35b-a3b-q4 · llama.cpp | General capability | 33/33 (100%) | 52.4 tok/s | 1904.5 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | qwen4-35b-a3b-q4 · llama.cpp | Office and knowledge work | 39/39 (100%) | 52.1 tok/s | 1863.4 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | qwen4-35b-a3b-q4 · llama.cpp | Engineering work | 29/30 (97%) | 52.1 tok/s | 1870.4 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | qwen4-35b-a3b-q4 · llama.cpp | Complex workflows | 23/27 (85%) | 51.7 tok/s | 1838.2 tok/s |

## Docbench

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-12-09 on llama.cpp: **85** (95% range 83–86, band 1). DocBlocks could use 99% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 81 | 74–86 |
| Writing new content | 89 | 86–92 |
| Diagrams and illustrations | 87 | 85–89 |
| Presentations | 86 | 83–89 |
| Study aids | 77 | 74–80 |
| Narration cleanup | 94 | 91–96 |

In general review it found, per document, 3.0 small fixes, 3.0 moderate changes and 1.8 substantial ones, and added 2.3 trivial and 0.8 wrong suggestions.

Earlier results for this build, measured before the one above under their own round’s tests, reviewer and Gezel version:

- 2026-12-06, pack 0.5.0: 80

[The model’s own page](https://huggingface.co/Qwen/Qwen4-35B-A3B) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
