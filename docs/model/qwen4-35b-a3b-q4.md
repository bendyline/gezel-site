# Qwen4 (35B-A3B, Q4)

Qwen's first open Qwen4 model: a mixture-of-experts with 35B parameters and 3B active per token, built for long agentic work, coding and documents. It also carries a 20B n-gram table that llama.cpp reads from disk as needed, so about 21 GB of the 33 GB Q4_K_M download stays in memory; on a Mac the MLX build keeps all of its 35 GB in memory. Its context cache is small, about 1.4 GB at 64K tokens in FP16. Reads images and video, calls tools, has four reasoning levels, and handles 1M tokens natively.

| At a glance | |
| --- | --- |
| Made by | Qwen |
| Download size | 32.9 GB |
| Parameters | 35B |
| Quantization | Q4_K_M |
| Context window | 262K tokens |
| Uses tools | Yes |
| Best for | Everyday work |
| Runs on | llama.cpp, MLX |
| License | Apache 2.0 |
| Added to the catalog | 2026-12-04 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Not measured yet. No [scorecard](https://gezel.com/docs/model-scorecard/) round has run this model or another build of it, which is not a verdict either way. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what a round measures, and you can run the same tests on your own machine:

```sh
gezel bench --model qwen4-35b-a3b-q4
```

[The model’s own page](https://huggingface.co/Qwen/Qwen4-35B-A3B) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
