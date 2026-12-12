# Inkling 2 Mini (26B-A3B, NVFP4)

Thinking Machines Lab's first open model. A 26B mixture of experts whose middle layers run three times for every token, so it reasons like a larger model while reading only about 5B parameters per token. Text and image input, thinking, tool calling, and a context window of up to 1M tokens. This build keeps the original NVFP4 experts, about 18GB. Needs 32GB of memory or more.

| At a glance | |
| --- | --- |
| Made by | Thinking Machines Lab |
| Download size | 17.6 GB |
| Parameters | 26B |
| Quantization | NVFP4 |
| Context window | 1049K tokens |
| Uses tools | Yes |
| Best for | Everyday work |
| Runs on | llama.cpp, MLX |
| License | Apache 2.0 |
| Added to the catalog | 2026-11-27 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Every [scorecard](https://gezel.com/docs/model-scorecard/) round that ran this model or another build of it, newest first. Each round is one machine, one day, one version of Gezel and one version of the tests, so **rounds are not comparable with each other**: a change to any of those can move a score without the model changing. Where a task ran fewer than three times, the result is a count rather than a percentage. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what each set contains.

| Round | Build | Task set | Passed | Output speed | Prefill speed |
| --- | --- | --- | --- | --- | --- |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | inkling2-mini-26b-nvfp4 · llama.cpp | General capability | 31/33 (94%) | 54.8 tok/s | 624.0 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | inkling2-mini-26b-nvfp4 · llama.cpp | Office and knowledge work | 39/39 (100%) | 52.8 tok/s | 608.5 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | inkling2-mini-26b-nvfp4 · llama.cpp | Engineering work | 30/30 (100%) | 52.4 tok/s | 605.4 tok/s |
| [2026-12-05 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/) | inkling2-mini-26b-nvfp4 · llama.cpp | Complex workflows | 22/27 (81%) | 50.7 tok/s | 584.9 tok/s |
| [2026-11-27 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-11-27-spark-inkling-qwen/) | inkling2-mini-26b-nvfp4 · llama.cpp | General capability | 33/33 (100%) | 46.2 tok/s | 454.9 tok/s |
| [2026-11-27 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-11-27-spark-inkling-qwen/) | inkling2-mini-26b-nvfp4 · llama.cpp | Office and knowledge work | 37/39 (95%) | 43.7 tok/s | 441.1 tok/s |
| [2026-11-27 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-11-27-spark-inkling-qwen/) | inkling2-mini-26b-nvfp4 · llama.cpp | Engineering work | 28/30 (93%) | 43.3 tok/s | 408.8 tok/s |
| [2026-11-27 · DGX Spark Class](https://gezel.com/docs/model-scorecard/2026-11-27-spark-inkling-qwen/) | inkling2-mini-26b-nvfp4 · llama.cpp | Complex workflows | 18/27 (67%) | 40.2 tok/s | 346.9 tok/s |

## Docbench

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-12-09 on llama.cpp: **86** (95% range 84–87, band 1). DocBlocks could use 100% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 78 | 73–82 |
| Writing new content | 90 | 88–92 |
| Diagrams and illustrations | 89 | 88–91 |
| Presentations | 89 | 86–92 |
| Study aids | 80 | 78–83 |
| Narration cleanup | 93 | 91–96 |

In general review it found, per document, 3.3 small fixes, 2.3 moderate changes and 1.3 substantial ones, and added 1.8 trivial and 0.5 wrong suggestions.

Earlier results for this build, measured before the one above under their own round’s tests, reviewer and Gezel version:

- 2026-12-06, pack 0.5.0: 85

[The model’s own page](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
