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

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-11-11 on llama.cpp: **59** (95% range 56–61, band 5). DocBlocks could use 98% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 34 | 28–39 |
| Writing new content | 74 | 69–78 |
| Diagrams and illustrations | 60 | 51–66 |
| Presentations | 78 | 72–82 |
| Study aids | 59 | 50–65 |
| Narration cleanup | 67 | 65–70 |

In general review it found, per document, 0.5 small fixes, 0.0 moderate changes and 0.0 substantial ones, and added 0.5 trivial and 0.0 wrong suggestions.

[The model’s own page](https://huggingface.co/ibm-granite/granite-4.2-3b) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
