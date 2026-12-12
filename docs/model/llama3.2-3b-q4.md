# Llama 3.2 (3B, Q4)

Meta's 3B chat model. Small enough to run on modest hardware, sharp enough to be a useful default.

| At a glance | |
| --- | --- |
| Made by | Meta |
| Download size | 2.0 GB |
| Parameters | 3B |
| Quantization | Q4_K_M |
| Context window | 128K tokens |
| Uses tools | Yes |
| Best for | Everyday work |
| Runs on | llama.cpp, MLX, Ollama |
| License | Llama 3.2 Community |
| Added to the catalog | 2026-08-15 |

Gezel downloads this model the first time it is needed, checks the file against its published hash, and applies tuned settings for it.

## Measured results

Not measured yet. No [scorecard](https://gezel.com/docs/model-scorecard/) round has run this model or another build of it, which is not a verdict either way. [How we test models](https://gezel.com/docs/how-we-test-models/) explains what a round measures, and you can run the same tests on your own machine:

```sh
gezel bench --model llama3.2-3b-q4
```

## Docbench

How well this build does DocBlocks’ document work, judged from 0 to 100 in the [docbench](https://gezel.com/docs/docbench/) round of 2026-12-09 on llama.cpp: **56** (95% range 54–58, band 7). DocBlocks could use 97% of its answers.

| Group | Score | 95% range |
| --- | --- | --- |
| Review and feedback | 27 | 23–32 |
| Writing new content | 68 | 64–72 |
| Diagrams and illustrations | 66 | 60–71 |
| Presentations | 63 | 56–69 |
| Study aids | 57 | 55–59 |
| Narration cleanup | 80 | 77–84 |

In general review it found, per document, 0.8 small fixes, 0.3 moderate changes and 0.3 substantial ones, and added 2.3 trivial and 1.5 wrong suggestions.

Earlier results for this build, measured before the one above under their own round’s tests, reviewer and Gezel version:

- 2026-11-11, pack 0.2.1: 54

[The model’s own page](https://ollama.com/library/llama3.2) · [Every model](https://gezel.com/docs/model-catalog/) · [Model scorecard](https://gezel.com/docs/model-scorecard/)
