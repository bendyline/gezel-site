# FrogNano 2609 (4B, Q4)

Microsoft's compact coding agent, derived from Qwen 3.5 4B and post-trained with reinforcement learning on software-engineering tasks. Built for repository work: navigating code, fixing bugs, editing files, and running tests. Text only in practice: it keeps Qwen's vision parts, but Microsoft did not train or evaluate them. Microsoft evaluated it at about 131K tokens of context with up to 8,192 generated tokens per turn. The Q4 download is 2.8 GB, a community quantization by bartowski.

| At a glance | |
| --- | --- |
| Made by | Microsoft |
| Download size | 2.8 GB |
| Parameters | 4B |
| Quantization | Q4_K_M |
| Context window | 131K tokens |
| Uses tools | Yes |
| Best for | Coding |
| Runs on | llama.cpp |
| License | Apache 2.0 |
| Added to the catalog | 2026-12-07 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Not measured yet. No [scorecard](https://gezel.com/docs/model-scorecard/) round has run this model or another build of it, which is not a verdict either way. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what a round measures, and you can run the same tests on your own machine:

```sh
gezel bench --model frognano-4b-2609-q4
```

[The model’s own page](https://huggingface.co/microsoft/FrogNano-4B-2609) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
