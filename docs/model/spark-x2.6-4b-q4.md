# Spark-X2.6 (4B, Q4)

XHToken's compact on-device agent model, tuned for tool use, coding and multi-step tasks. Three of every four layers use a 512-token sliding window, so its context cache is small: about 2.4 GB at 64K tokens in FP16, half that at Gezel's default cache setting. The Q4 download is 3.5 GB. Text-only, with adjustable thinking, native tool calling, and English + Chinese.

| At a glance | |
| --- | --- |
| Made by | XHToken |
| Download size | 3.5 GB |
| Parameters | 4B |
| Quantization | Q4_K_M |
| Context window | 262K tokens |
| Uses tools | Yes |
| Best for | Everyday work |
| Runs on | llama.cpp |
| License | Apache 2.0 |
| Added to the catalog | 2026-11-19 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Every [scorecard](https://gezel.com/docs/model-scorecard/) round that ran this model or another build of it, newest first. Each round is one machine, one day, one version of Gezel and one version of the tests, so **rounds are not comparable with each other**: a change to any of those can move a score without the model changing. Where a task ran fewer than three times, the result is a count rather than a percentage. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what each set contains.

| Round | Build | Task set | Passed | Output speed | Prefill speed |
| --- | --- | --- | --- | --- | --- |
| [2026-11-27 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-27-windows-spark-bonsai-native-0-1-63/) | spark-x2.6-4b-q4 · llama.cpp | General capability | 24/33 (73%) | 90.0 tok/s | 4443.0 tok/s |
| [2026-11-27 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-27-windows-spark-bonsai-native-0-1-63/) | spark-x2.6-4b-q4 · llama.cpp | Office and knowledge work | 32/39 (82%) | 86.4 tok/s | 4480.4 tok/s |
| [2026-11-27 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-27-windows-spark-bonsai-native-0-1-63/) | spark-x2.6-4b-q4 · llama.cpp | Engineering work | 24/30 (80%) | 86.4 tok/s | 4105.9 tok/s |
| [2026-11-27 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-27-windows-spark-bonsai-native-0-1-63/) | spark-x2.6-4b-q4 · llama.cpp | Complex workflows | 17/27 (63%) | 79.7 tok/s | 3442.4 tok/s |

## Docbench

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-12-09 on llama.cpp: **69** (95% range 66–72, band 4). DocBlocks could use 92% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 42 | 30–53 |
| Writing new content | 84 | 81–87 |
| Diagrams and illustrations | 74 | 72–77 |
| Presentations | 81 | 78–84 |
| Study aids | 71 | 68–73 |
| Narration cleanup | 87 | 80–93 |

In general review it found, per document, 2.3 small fixes, 1.0 moderate changes and 0.3 substantial ones, and added 0.0 trivial and 0.3 wrong suggestions.

Earlier results for this build, measured before the one above under their own round’s tests, reviewer and Gezel version:

- 2026-12-06, pack 0.5.0: 66

[The model’s own page](https://huggingface.co/XHToken/Spark-X2.6-4B) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
