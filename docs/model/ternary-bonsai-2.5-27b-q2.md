# Ternary Bonsai 2.5 27B (2-bit)

PrismML's agentic ternary rework of Qwen 3.8 27B. Every weight is -1, 0, or +1, which fits a 27B-class model with thinking, native tool calling, image understanding, and 262K context into about 7.9GB. PrismML reports tool calling on par with the full-precision model and most of its coding strength. This is the Q2_0 packing that runs on stock llama.cpp, with PrismML's multi-token prediction head for faster replies. A good fit for machines with 16GB or more of memory.

| At a glance | |
| --- | --- |
| Made by | PrismML |
| Download size | 7.9 GB |
| Parameters | 27B |
| Quantization | Q2_0 |
| Context window | 262K tokens |
| Uses tools | Yes |
| Best for | Everyday work |
| Runs on | llama.cpp |
| License | Apache 2.0 |
| Added to the catalog | 2026-11-24 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Every [scorecard](https://gezel.com/docs/model-scorecard/) round that ran this model or another build of it, newest first. Each round is one machine, one day, one version of Gezel and one version of the tests, so **rounds are not comparable with each other**: a change to any of those can move a score without the model changing. Where a task ran fewer than three times, the result is a count rather than a percentage. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what each set contains.

| Round | Build | Task set | Passed | Output speed | Prefill speed |
| --- | --- | --- | --- | --- | --- |
| [2026-11-27 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-27-windows-spark-bonsai-native-0-1-63/) | ternary-bonsai-2.5-27b-q2 · llama.cpp | General capability | 31/33 (94%) | 16.8 tok/s | 679.3 tok/s |
| [2026-11-27 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-27-windows-spark-bonsai-native-0-1-63/) | ternary-bonsai-2.5-27b-q2 · llama.cpp | Office and knowledge work | 31/39 (79%) | 15.6 tok/s | 668.7 tok/s |
| [2026-11-27 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-27-windows-spark-bonsai-native-0-1-63/) | ternary-bonsai-2.5-27b-q2 · llama.cpp | Engineering work | 18/30 (60%) | 15.5 tok/s | 666.0 tok/s |
| [2026-11-27 · win32 · AMD Ryzen AI 9 HX 370 w/ Radeon 890M](https://gezel.com/docs/model-scorecard/2026-11-27-windows-spark-bonsai-native-0-1-63/) | ternary-bonsai-2.5-27b-q2 · llama.cpp | Complex workflows | 19/26 (73%) | 13.3 tok/s | 621.6 tok/s |

[The model’s own page](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
