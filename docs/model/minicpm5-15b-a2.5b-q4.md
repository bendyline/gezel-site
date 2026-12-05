# MiniCPM5 (15B-A2.5B, Q4)

OpenBMB's MiniCPM5 mixture-of-experts model: 15B parameters with 2.5B active per token, so it runs at the speed of a small model. Post-trained with RL and on-policy distillation for tool use, coding, agent work and long context. Its context cache is small, about 1.9 GB at 64K tokens in FP16. The Q4 download is 9.1 GB. Text-only, with adjustable thinking, native tool calling, and English + Chinese.

| At a glance | |
| --- | --- |
| Made by | OpenBMB |
| Download size | 9.1 GB |
| Parameters | 15B |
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
gezel bench --model minicpm5-15b-a2.5b-q4
```

[The model’s own page](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
