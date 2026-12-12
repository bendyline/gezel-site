# MiniCPM5 (15B-A2.5B, Q4)

OpenBMB's MiniCPM5 mixture-of-experts model: 15B parameters with 2.5B active per token, so it runs at the speed of a small model. Post-trained with RL and on-policy distillation for tool use, coding, agent work and long context. Its context cache is small, about 1.8 GB at 64K tokens in FP16. The Q4 download is 8.5 GB. Text-only, with adjustable thinking, native tool calling, and English + Chinese.

| At a glance | |
| --- | --- |
| Made by | OpenBMB |
| Download size | 9.1 GB |
| Parameters | 15B |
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
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | minicpm5-15b-a2.5b-q4 · llama.cpp | General capability | 27/33 (82%) | 87.7 tok/s | 2998.6 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | minicpm5-15b-a2.5b-q4 · llama.cpp | Office and knowledge work | 31/39 (79%) | 84.3 tok/s | 2961.8 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | minicpm5-15b-a2.5b-q4 · llama.cpp | Engineering work | 30/30 (100%) | 84.9 tok/s | 2861.6 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | minicpm5-15b-a2.5b-q4 · llama.cpp | Complex workflows | 22/27 (81%) | 73.0 tok/s | 2600.2 tok/s |

## Docbench

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-12-09 on llama.cpp: **73** (95% range 69–76, band 4). DocBlocks could use 93% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 46 | 33–59 |
| Writing new content | 87 | 84–90 |
| Diagrams and illustrations | 75 | 72–78 |
| Presentations | 81 | 78–85 |
| Study aids | 77 | 75–79 |
| Narration cleanup | 93 | 88–98 |

In general review it found, per document, 3.3 small fixes, 1.3 moderate changes and 1.0 substantial ones, and added 0.3 trivial and 0.0 wrong suggestions.

Earlier results for this build, measured before the one above under their own round’s tests, reviewer and Gezel version:

- 2026-12-06, pack 0.5.0: 75

[The model’s own page](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
