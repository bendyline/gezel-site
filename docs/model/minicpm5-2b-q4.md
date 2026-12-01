# MiniCPM5 (2B, Q4)

OpenBMB's MiniCPM5 at 2B parameters: a dense Llama-architecture deep-thinking model post-trained with RL and on-policy distillation for tool use, coding and long context, with a 128K context window. Sized for phones with 4 GB or more.

| At a glance | |
| --- | --- |
| Made by | OpenBMB |
| Download size | 1.6 GB |
| Parameters | 2B |
| Quantization | Q4_K_M |
| Context window | 131K tokens |
| Uses tools | Yes |
| Best for | Everyday work |
| Runs on | llama.cpp, MLX |
| License | Apache-2.0 |
| Added to the catalog | 2026-09-27 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Every [scorecard](https://gezel.com/docs/model-scorecard/) round that ran this model or another build of it, newest first. Each round is one machine, one day, one version of Gezel and one version of the tests, so **rounds are not comparable with each other**: a change to any of those can move a score without the model changing. Where a task ran fewer than three times, the result is a count rather than a percentage. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what each set contains.

| Round | Build | Task set | Passed | Output speed | Prefill speed |
| --- | --- | --- | --- | --- | --- |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | minicpm5-2b-q4 · llama.cpp | General capability | 11/33 (33%) | 148.5 tok/s | 6761.8 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | minicpm5-2b-q4 · llama.cpp | Office and knowledge work | 22/39 (56%) | 147.5 tok/s | 6212.3 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | minicpm5-2b-q4 · llama.cpp | Engineering work | 14/30 (47%) | 143.1 tok/s | 5823.1 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | minicpm5-2b-q4 · llama.cpp | Complex workflows | 7/27 (26%) | 138.8 tok/s | 5189.1 tok/s |

## Docbench

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-11-11 on llama.cpp: **59** (95% range 57–62, band 5). DocBlocks could use 97% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 35 | 28–41 |
| Writing new content | 74 | 68–80 |
| Diagrams and illustrations | 60 | 54–66 |
| Presentations | 75 | 71–79 |
| Study aids | 59 | 56–62 |
| Narration cleanup | 75 | 69–81 |

In general review it found, per document, 1.7 small fixes, 0.3 moderate changes and 0.3 substantial ones, and added 1.3 trivial and 1.3 wrong suggestions.

[The model’s own page](https://huggingface.co/openbmb/MiniCPM5-2B) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
