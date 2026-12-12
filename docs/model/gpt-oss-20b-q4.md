# GPT-OSS (20B, MoE, Q4)

OpenAI's open-weight 20B-parameter Mixture-of-Experts model (~3.6B active per token). Configurable reasoning effort (low/medium/high), full chain-of-thought access, and native function-calling. Lower-latency frontier-class on-device option for machines with 16GB+ memory.

| At a glance | |
| --- | --- |
| Made by | OpenAI |
| Download size | 12.0 GB |
| Parameters | 20B |
| Quantization | Q4_K_M |
| Context window | 131K tokens |
| Uses tools | Yes |
| Best for | Reasoning |
| Runs on | llama.cpp, MLX, Ollama |
| License | Apache 2.0 |
| Added to the catalog | 2026-08-15 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Not measured yet. No [scorecard](https://gezel.com/docs/model-scorecard/) round has run this model or another build of it, which is not a verdict either way. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what a round measures, and you can run the same tests on your own machine:

```sh
gezel bench --model gpt-oss-20b-q4
```

## Docbench

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-12-09 on llama.cpp: **70** (95% range 67–73, band 4). DocBlocks could use 97% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 45 | 35–53 |
| Writing new content | 81 | 78–85 |
| Diagrams and illustrations | 79 | 73–84 |
| Presentations | 79 | 74–84 |
| Study aids | 70 | 66–74 |
| Narration cleanup | 86 | 80–91 |

In general review it found, per document, 3.0 small fixes, 1.0 moderate changes and 0.0 substantial ones, and added 1.3 trivial and 0.0 wrong suggestions.

Earlier results for this build, measured before the one above under their own round’s tests, reviewer and Gezel version:

- 2026-11-12, pack 0.2.2: 67
- 2026-11-11, pack 0.2.1: 58

[The model’s own page](https://ollama.com/library/gpt-oss) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
