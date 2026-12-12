# Ripple 65B Preview (Q4)

Ricursive Intelligence's Ripple 65B Preview, a dense 65B model whose post-training focused on agentic coding. A preview release with light post-training. Most of its 80 layers attend to a sliding window, so its context cache is about 5 GB at 64K tokens in FP16. Every parameter runs for every token, so it writes more slowly than a mixture-of-experts model of the same size. The Q4 download is 38.8 GB, so it needs a computer with 64 GB of memory or more. Runs on llama.cpp; there is no MLX build Gezel can load yet. Text-only; it always reasons before answering, and calls tools natively.

| At a glance | |
| --- | --- |
| Made by | Ricursive Intelligence |
| Download size | 38.8 GB |
| Parameters | 65B |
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
gezel bench --model ripple-65b-preview-q4
```

[The model’s own page](https://huggingface.co/ricursiveAI/Ripple-65B-Preview) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
