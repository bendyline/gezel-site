# Qwen 3.5 (9B, Q4)

Alibaba's Qwen 3.5 at 9B parameters. Multimodal (text + images), native tool calling, 256K context. Strong reasoning + tool use for devices with a 12GB+ inference budget — the small-tier sweet spot for tool-heavy work.

| At a glance | |
| --- | --- |
| Made by | Alibaba |
| Download size | 5.9 GB |
| Parameters | 9B |
| Quantization | Q4_K_M |
| Context window | 262K tokens |
| Uses tools | Yes |
| Best for | Everyday work |
| Runs on | llama.cpp, MLX, Ollama |
| License | Apache 2.0 |
| Added to the catalog | 2026-08-15 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Every [scorecard](https://gezel.com/docs/model-scorecard/) round that ran this model or another build of it, newest first. Each round is one machine, one day, one version of Gezel and one version of the tests, so **rounds are not comparable with each other**: a change to any of those can move a score without the model changing. Where a task ran fewer than three times, the result is a count rather than a percentage. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what each set contains.

| Round | Build | Task set | Passed | Output speed | Prefill speed |
| --- | --- | --- | --- | --- | --- |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | qwen3.5-9b-q4 · llama.cpp | General capability | 26/33 (79%) | — | — |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | qwen3.5-9b-q4 · llama.cpp | Office and knowledge work | 31/38 (82%) | 58.5 tok/s | 2164.6 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | qwen3.5-9b-q4 · llama.cpp | Engineering work | 26/30 (87%) | 58.2 tok/s | 2001.4 tok/s |
| [2026-11-11 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-11-windows-small-outcome-bare/) | qwen3.5-9b-q4 · llama.cpp | Complex workflows | 14/27 (52%) | 58.3 tok/s | 1948.3 tok/s |
| [2026-10-25 · Mac · Apple M5 Max](https://gezel.com/docs/model-scorecard/2026-10-25-m5max-bolt-five/) | qwen3.5-9b-q4 · MLX | General capability | 21/33 (64%) | 63.5 tok/s | — |
| [2026-10-20 · rtx5070ti-core-continuation-64k](https://gezel.com/docs/model-scorecard/2026-10-20-rtx5070ti-core-continuation-64k/) | qwen3.5-9b-q4 · llama.cpp | General capability | 20/26 (some tasks run 2× — count not rate) | 77.3 tok/s | 2468.4 tok/s |
| [2026-10-20 · rtx5070ti-core-original-64k](https://gezel.com/docs/model-scorecard/2026-10-20-rtx5070ti-core-original-64k/) (partial) | qwen3.5-9b-q4 · llama.cpp | General capability | 4/7 (some tasks run once — count not rate) | 83.9 tok/s | 2428.4 tok/s |
| [2026-09-04 · win32 · AMD Ryzen 9 7950X3D 16-Core Processor](https://gezel.com/docs/model-scorecard/2026-09-04-win32-amd-ryzen-9-7950x3d-16-core-proces/) | qwen3.5-9b-q4 · llama.cpp | General capability | 26/33 (79%) | 122.9 tok/s | 2143.0 tok/s |
| [2026-09-04 · win32 · AMD Ryzen 9 7950X3D 16-Core Processor](https://gezel.com/docs/model-scorecard/2026-09-04-win32-amd-ryzen-9-7950x3d-16-core-proces/) | qwen3.5-9b-q4 · llama.cpp | Office and knowledge work | 32/39 (82%) | 122.9 tok/s | 2143.0 tok/s |
| [2026-09-03 · Mac · Apple M2](https://gezel.com/docs/model-scorecard/2026-09-03-mac-apple-m2/) | qwen3.5-9b-q4 · llama.cpp | General capability | 9/11 (some tasks run once — count not rate) | 9.2 tok/s | 121.0 tok/s |
| [2026-09-03 · Mac · Apple M2](https://gezel.com/docs/model-scorecard/2026-09-03-mac-apple-m2/) | qwen3.5-9b-q4 · llama.cpp | Office and knowledge work | 11/13 (some tasks run once — count not rate) | 9.2 tok/s | 121.0 tok/s |
| [2026-09-02 · Ryzen AI HX 370 + RTX 5070 Ti Laptop](https://gezel.com/docs/model-scorecard/2026-09-02-ryzen-ai-hx-370-core-productivity/) | qwen3.5-9b-q4 · llama.cpp | General capability | 9/11 (some tasks run once — count not rate) | 29.9 tok/s | 329.0 tok/s |
| [2026-09-02 · Ryzen AI HX 370 + RTX 5070 Ti Laptop](https://gezel.com/docs/model-scorecard/2026-09-02-ryzen-ai-hx-370-core-productivity/) | qwen3.5-9b-q4 · llama.cpp | Office and knowledge work | 12/13 (some tasks run once — count not rate) | 29.9 tok/s | 329.0 tok/s |
| [2026-08-22 · Mac · Apple M4 Max](https://gezel.com/docs/model-scorecard/2026-08-22-mac-apple-m4-max/) | qwen3.5-9b-q4 · MLX | General capability | 28/33 (85%) | 62.9 tok/s | 787.0 tok/s |
| [2026-08-22 · Mac · Apple M4 Max](https://gezel.com/docs/model-scorecard/2026-08-22-mac-apple-m4-max/) | qwen3.5-9b-q4 · MLX | Office and knowledge work | 31/39 (79%) | 62.9 tok/s | 787.0 tok/s |

A partial round reran only some of a set’s tasks, usually to check a fix. It is not a score for the whole set.

## Docbench

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-12-09 on llama.cpp: **76** (95% range 74–78, band 3). DocBlocks could use 99% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 56 | 50–62 |
| Writing new content | 87 | 84–90 |
| Diagrams and illustrations | 79 | 75–82 |
| Presentations | 85 | 82–89 |
| Study aids | 75 | 73–77 |
| Narration cleanup | 88 | 83–93 |

In general review it found, per document, 2.5 small fixes, 1.0 moderate changes and 0.0 substantial ones, and added 0.0 trivial and 1.8 wrong suggestions.

Earlier results for this build, measured before the one above under their own round’s tests, reviewer and Gezel version:

- 2026-11-11, pack 0.2.1: 72

[The model’s own page](https://ollama.com/library/qwen3.5) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
