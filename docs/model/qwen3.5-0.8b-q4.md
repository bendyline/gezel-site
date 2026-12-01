# Qwen 3.5 (0.8B, Q4)

Alibaba's Qwen 3.5 at 0.8B parameters, the smallest of the family, with native tool calling and a 256K context window. Sized for phones and e-readers with 3-4 GB of memory.

| At a glance | |
| --- | --- |
| Made by | Alibaba |
| Download size | 0.5 GB |
| Parameters | 0.8B |
| Quantization | Q4_K_M |
| Context window | 256K tokens |
| Uses tools | Yes |
| Best for | Everyday work |
| Runs on | llama.cpp, MLX, Ollama |
| License | Apache-2.0 |
| Added to the catalog | 2026-09-27 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Every [scorecard](https://gezel.com/docs/model-scorecard/) round that ran this model or another build of it, newest first. Each round is one machine, one day, one version of Gezel and one version of the tests, so **rounds are not comparable with each other**: a change to any of those can move a score without the model changing. Where a task ran fewer than three times, the result is a count rather than a percentage. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what each set contains.

| Round | Build | Task set | Passed | Output speed | Prefill speed |
| --- | --- | --- | --- | --- | --- |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | qwen3.5-0.8b-q4 · llama.cpp | General capability | 2/33 (6%) | 335.2 tok/s | 12082.5 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | qwen3.5-0.8b-q4 · llama.cpp | Office and knowledge work | 1/39 (3%) | 288.5 tok/s | 12469.0 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | qwen3.5-0.8b-q4 · llama.cpp | Engineering work | 1/30 (3%) | 285.3 tok/s | 11050.0 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | qwen3.5-0.8b-q4 · llama.cpp | Complex workflows | 1/27 (4%) | 265.0 tok/s | 8837.4 tok/s |

## Docbench

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-11-11 on llama.cpp: **43** (95% range 40–45, band 7). DocBlocks could use 88% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 20 | 16–25 |
| Writing new content | 56 | 52–60 |
| Diagrams and illustrations | 32 | 24–39 |
| Presentations | 70 | 65–75 |
| Study aids | 46 | 42–51 |
| Narration cleanup | 67 | 61–71 |

In general review it found, per document, 0.7 small fixes, 0.0 moderate changes and 0.0 substantial ones, and added 3.3 trivial and 0.3 wrong suggestions.

[The model’s own page](https://ollama.com/library/qwen3.5) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
