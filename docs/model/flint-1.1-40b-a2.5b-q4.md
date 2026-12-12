# Flint 1.1 (40B-A2.5B, Q4)

Recursive's Flint 1.1, a mixture-of-experts model built for coding agents: 40B parameters with about 2.5B active per token, so it runs at the speed of a small model. It is trained to investigate a codebase, fix bugs, implement features and write tests through tool calls. Most of its layers attend to a short sliding window, so its context cache is small, about 2 GB at 64K tokens in FP16. The Q4 download is 23.4 GB; on Apple silicon it uses Recursive's own INT4 build (25.1 GB), which was trained in that format. Text-only; it always reasons before answering, and calls tools natively.

| At a glance | |
| --- | --- |
| Made by | Recursive |
| Download size | 25.1 GB |
| Parameters | 40B |
| Quantization | Q4_K_M |
| Context window | 262K tokens |
| Uses tools | Yes |
| Best for | Coding |
| Runs on | llama.cpp, MLX |
| License | Apache 2.0 |
| Added to the catalog | 2026-12-08 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Not measured yet. No [scorecard](https://gezel.com/docs/model-scorecard/) round has run this model or another build of it, which is not a verdict either way. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what a round measures, and you can run the same tests on your own machine:

```sh
gezel bench --model flint-1.1-40b-a2.5b-q4
```

[The model’s own page](https://huggingface.co/RecursiveSI/flint-v1.1) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
