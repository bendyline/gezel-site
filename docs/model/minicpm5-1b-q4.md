# MiniCPM5 (1B, Q4)

OpenBMB's MiniCPM5 at 1B parameters: a dense Llama-architecture model post-trained with RL and on-policy distillation for tool use and coding, with switchable thinking and a 128K context window. Sized for phones and e-readers.

| At a glance | |
| --- | --- |
| Made by | OpenBMB |
| Download size | 0.7 GB |
| Parameters | 1B |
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
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | minicpm5-1b-q4 · llama.cpp | General capability | 0/33 (0%) | 299.1 tok/s | 15427.1 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | minicpm5-1b-q4 · llama.cpp | Office and knowledge work | 0/39 (0%) | 236.8 tok/s | 13763.5 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | minicpm5-1b-q4 · llama.cpp | Engineering work | 0/30 (0%) | 293.4 tok/s | 13768.6 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | minicpm5-1b-q4 · llama.cpp | Complex workflows | 3/27 (11%) | 301.9 tok/s | 13388.2 tok/s |

## Docbench

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-11-11 on llama.cpp: **37** (95% range 35–40, band 8). DocBlocks could use 85% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 14 | 12–17 |
| Writing new content | 54 | 49–59 |
| Diagrams and illustrations | 32 | 23–42 |
| Presentations | 63 | 55–70 |
| Study aids | 34 | 30–38 |
| Narration cleanup | 48 | 37–56 |

In general review it found, per document, 0.0 small fixes, 0.0 moderate changes and 0.3 substantial ones, and added 3.3 trivial and 1.0 wrong suggestions.

[The model’s own page](https://huggingface.co/openbmb/MiniCPM5-1B) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
