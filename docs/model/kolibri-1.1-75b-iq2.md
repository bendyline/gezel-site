# Kolibri 1.1 (75B-A3B, 2-bit)

Aleph Alpha's German and English reasoning model. A 75B mixture of experts with about 3.4B active per token, so replies come quickly once it fits, plus thinking, tool calling, and a 262K context window with sparse attention that keeps long documents affordable. This 2-bit packing is about 21GB; Aleph Alpha measures it 2.6 points below the full model. Needs 32GB of memory or more.

| At a glance | |
| --- | --- |
| Made by | Aleph Alpha |
| Download size | 21.3 GB |
| Parameters | 75B |
| Quantization | IQ2_XS |
| Context window | 262K tokens |
| Uses tools | Yes |
| Best for | Everyday work |
| Runs on | llama.cpp |
| License | Apache 2.0 |
| Added to the catalog | 2026-11-25 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Not measured yet. No [scorecard](https://gezel.com/docs/model-scorecard/) round has run this model or another build of it, which is not a verdict either way. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what a round measures, and you can run the same tests on your own machine:

```sh
gezel bench --model kolibri-1.1-75b-iq2
```

[The model’s own page](https://huggingface.co/Aleph-Alpha/Kolibri-1.1-GGUF) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
