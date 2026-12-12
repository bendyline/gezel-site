# Granite 4.2 (3B, Q4)

IBM's compact dense Granite 4.2 reasoning model at 3B parameters. Text-only, with native thinking, native tool calling, multilingual support, and a 128K context window. Q4 builds are a lightweight option for machines with 8GB+ usable memory.

| At a glance | |
| --- | --- |
| Made by | IBM Granite |
| Download size | 2.2 GB |
| Parameters | 3B |
| Quantization | Q4_K_M |
| Context window | 131K tokens |
| Uses tools | Yes |
| Best for | Reasoning |
| Runs on | llama.cpp, MLX |
| License | Apache 2.0 |
| Added to the catalog | 2026-08-25 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Every [scorecard](https://gezel.com/docs/model-scorecard/) round that ran this model or another build of it, newest first. Each round is one machine, one day, one version of Gezel and one version of the tests, so **rounds are not comparable with each other**: a change to any of those can move a score without the model changing. Where a task ran fewer than three times, the result is a count rather than a percentage. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what each set contains.

| Round | Build | Task set | Passed | Output speed | Prefill speed |
| --- | --- | --- | --- | --- | --- |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | granite4.2-3b-q4 · llama.cpp | General capability | 14/32 (44%) | 104.4 tok/s | 4085.2 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | granite4.2-3b-q4 · llama.cpp | Office and knowledge work | 18/38 (47%) | 101.1 tok/s | 4080.1 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | granite4.2-3b-q4 · llama.cpp | Engineering work | 11/30 (37%) | 100.5 tok/s | 3513.6 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | granite4.2-3b-q4 · llama.cpp | Complex workflows | 9/27 (33%) | 96.2 tok/s | 2956.6 tok/s |

## Docbench

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-12-09 on llama.cpp: **67** (95% range 65–69, band 5). DocBlocks could use 99% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 44 | 37–51 |
| Writing new content | 79 | 75–82 |
| Diagrams and illustrations | 73 | 69–76 |
| Presentations | 77 | 72–81 |
| Study aids | 67 | 65–70 |
| Narration cleanup | 83 | 81–86 |

In general review it found, per document, 2.0 small fixes, 0.3 moderate changes and 0.0 substantial ones, and added 0.0 trivial and 0.0 wrong suggestions.

Earlier results for this build, measured before the one above under their own round’s tests, reviewer and Gezel version:

- 2026-11-11, pack 0.2.1: 59

[The model’s own page](https://huggingface.co/ibm-granite/granite-4.2-3b) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
