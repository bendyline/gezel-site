# Every model

These are all the AI models in Gezel’s catalog. Each one runs on your own computer through an engine Gezel installs for you, and Gezel recommends the ones that fit your hardware when you set it up. The [model scorecard](https://gezel.com/docs/model-scorecard/) shows how the models we test actually do on real jobs, and [Local models and tiers](https://gezel.com/docs/local-models-and-tiers/) explains how to choose.

## Chat models (83)

The models Gezel thinks and writes with, recommended first. **Measured** is the share of tasks the model (or another build of it) passed in its most recent full [scorecard](https://gezel.com/docs/model-scorecard/) round, preferring the general set, with the machine that round ran on. Follow it to every round on the model’s page. Rounds are not comparable with each other, and a number from a workstation is not a promise about a laptop. **Docbench** is the build’s score from 0 to 100 on DocBlocks’ document work (review, writing, diagrams, slides, study aids) in its newest [docbench](https://gezel.com/docs/docbench/) round.

| Model | Measured | Docbench | Size | Context | Tools | Best for | Runs on | License |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Qwen 3.8 (27B, Q4)](https://gezel.com/docs/model/qwen3.8-27b-q4/) | [100% general (NVIDIA GB10)](https://gezel.com/docs/model/qwen3.8-27b-q4/#measured-results) | [84](https://gezel.com/docs/model/qwen3.8-27b-q4/#docbench) | 16.5 GB | 262K | Yes | Everyday work | llama.cpp, MLX | Apache 2.0 |
| [Qwen 3.8 (27B, Q3)](https://gezel.com/docs/model/qwen3.8-27b-q3/) | [97% general (M4 Max)](https://gezel.com/docs/model/qwen3.8-27b-q3/#measured-results) | Not yet | 13.1 GB | 262K | Yes | Everyday work | llama.cpp | Apache 2.0 |
| [Qwen 3.8 (27B, Q2)](https://gezel.com/docs/model/qwen3.8-27b-q2/) | [21/26 general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/qwen3.8-27b-q2/#measured-results) | [84](https://gezel.com/docs/model/qwen3.8-27b-q2/#docbench) | 9.8 GB | 262K | Yes | Everyday work | llama.cpp | Apache 2.0 |
| [Qwen 3.6 (27B, Q4)](https://gezel.com/docs/model/qwen3.6-27b-q4/) | [97% general (M4 Max)](https://gezel.com/docs/model/qwen3.6-27b-q4/#measured-results) | Not yet | 17.1 GB | 262K | Yes | Everyday work | llama.cpp, MLX, Ollama | Apache 2.0 |
| [Qwen 3.6 (27B, Q8)](https://gezel.com/docs/model/qwen3.6-27b-q8/) | [97% general (unknown)](https://gezel.com/docs/model/qwen3.6-27b-q8/#measured-results) | Not yet | 29.0 GB | 262K | Yes | Everyday work | llama.cpp, MLX | Apache 2.0 |
| [Qwen 3.6 (35B-A3B, Q4)](https://gezel.com/docs/model/qwen3.6-35b-a3b-q4/) | [94% general (M5 Max)](https://gezel.com/docs/model/qwen3.6-35b-a3b-q4/#measured-results) | [82](https://gezel.com/docs/model/qwen3.6-35b-a3b-q4/#docbench) | 22.7 GB | 262K | Yes | Everyday work | llama.cpp, MLX | Apache 2.0 |
| [Qwen 3.6 (35B-A3B, Q8)](https://gezel.com/docs/model/qwen3.6-35b-a3b-q8/) | [94% general (M5 Max)](https://gezel.com/docs/model/qwen3.6-35b-a3b-q8/#measured-results) | Not yet | 37.8 GB | 262K | Yes | Everyday work | llama.cpp, MLX | Apache 2.0 |
| [Qwen 3.8 (27B, IQ1_S)](https://gezel.com/docs/model/qwen3.8-27b-iq1-s/) | [42% general (M4 Max)](https://gezel.com/docs/model/qwen3.8-27b-iq1-s/#measured-results) | Not yet | 6.2 GB | 262K | Yes | Everyday work | llama.cpp | Apache 2.0 |
| [Qwen 3.8 (27B, Q6)](https://gezel.com/docs/model/qwen3.8-27b-q6/) | [97% general (M4 Max)](https://gezel.com/docs/model/qwen3.8-27b-q6/#measured-results) | Not yet | 22.0 GB | 262K | Yes | Everyday work | llama.cpp, MLX | Apache 2.0 |
| [Qwen 3.8 (27B, Q8)](https://gezel.com/docs/model/qwen3.8-27b-q8/) | [97% general (M4 Max)](https://gezel.com/docs/model/qwen3.8-27b-q8/#measured-results) | Not yet | 29.0 GB | 262K | Yes | Everyday work | llama.cpp, MLX | Apache 2.0 |
| [Gemma 4 (12B, Q4)](https://gezel.com/docs/model/gemma4-12b-q4/) | [97% general (NVIDIA GB10)](https://gezel.com/docs/model/gemma4-12b-q4/#measured-results) | [81](https://gezel.com/docs/model/gemma4-12b-q4/#docbench) | 6.7 GB | 256K | Yes | Everyday work | llama.cpp, MLX | Apache 2.0 |
| [Gemma 4 (12B, Q8)](https://gezel.com/docs/model/gemma4-12b-q8/) | [91% general (M4 Max)](https://gezel.com/docs/model/gemma4-12b-q8/#measured-results) | Not yet | 12.7 GB | 256K | Yes | Everyday work | llama.cpp, MLX | Apache 2.0 |
| [Gemma 4 (26B, MoE, Q4)](https://gezel.com/docs/model/gemma4-26b-q4/) | [85% general (AMD Radeon AI PRO R9700)](https://gezel.com/docs/model/gemma4-26b-q4/#measured-results) | Not yet | 14.2 GB | 256K | Yes | Everyday work | llama.cpp, MLX, Ollama | Apache 2.0 |
| [Gemma 4 (31B, Q4)](https://gezel.com/docs/model/gemma4-31b-q4/) | [97% general (NVIDIA GB10)](https://gezel.com/docs/model/gemma4-31b-q4/#measured-results) | Not yet | 17.3 GB | 256K | Yes | Everyday work | llama.cpp, MLX, Ollama | Apache 2.0 |
| [Gemma 4 (E2B, Q4)](https://gezel.com/docs/model/gemma4-e2b-q4/) | [52% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/gemma4-e2b-q4/#measured-results) | [68](https://gezel.com/docs/model/gemma4-e2b-q4/#docbench) | 2.6 GB | 128K | Yes | Everyday work | llama.cpp, MLX, Ollama | Apache 2.0 |
| [Gemma 4 (E4B, Q4)](https://gezel.com/docs/model/gemma4-e4b-q4/) | [82% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/gemma4-e4b-q4/#measured-results) | [78](https://gezel.com/docs/model/gemma4-e4b-q4/#docbench) | 4.2 GB | 128K | Yes | Everyday work | llama.cpp, MLX, Ollama | Apache 2.0 |
| [BTL-4 (35B-A3B, Q4)](https://gezel.com/docs/model/btl4-35b-q4/) | [85% general (M5 Max)](https://gezel.com/docs/model/btl4-35b-q4/#measured-results) | Not yet | 21.4 GB | 262K | Yes | Coding | llama.cpp | Apache 2.0 |
| [BTL-4 Compact (35B-A3B, IQ2_XXS)](https://gezel.com/docs/model/btl4-compact-iq2/) | [88% general (M4 Max)](https://gezel.com/docs/model/btl4-compact-iq2/#measured-results) | Not yet | 10.0 GB | 262K | Yes | Coding | llama.cpp | Apache 2.0 |
| [DeepSeek R1 (8B, Q4)](https://gezel.com/docs/model/deepseek-r1-8b-q4/) | Not yet | Not yet | 5.2 GB | 128K | Yes | Reasoning | llama.cpp, MLX, Ollama | MIT |
| [DeepSeek V4 Flash (FP4)](https://gezel.com/docs/model/deepseek-v4-flash-284b-q4/) | [100% general (NVIDIA GB10)](https://gezel.com/docs/model/deepseek-v4-flash-284b-q4/#measured-results) | Not yet | 164.6 GB | 1000K | Yes | Reasoning | llama.cpp, MLX, DwarfStar | MIT |
| [DeepSeek V4 Flash (IQ2_XXS)](https://gezel.com/docs/model/deepseek-v4-flash-284b-q2/) | [100% general (NVIDIA GB10)](https://gezel.com/docs/model/deepseek-v4-flash-284b-q2/#measured-results) | Not yet | 86.7 GB | 1000K | Yes | Reasoning | llama.cpp, DwarfStar | MIT |
| [DeepSeek V4 Flash (mixed 2/4-bit)](https://gezel.com/docs/model/deepseek-v4-flash-284b-q2q4/) | Not yet | Not yet | 97.6 GB | 1000K | Yes | Reasoning | llama.cpp, DwarfStar | MIT |
| [DeepSeek V4 Flash (MXFP4)](https://gezel.com/docs/model/deepseek-v4-flash-284b-mxfp4/) | [100% general (NVIDIA GB10)](https://gezel.com/docs/model/deepseek-v4-flash-284b-mxfp4/#measured-results) | Not yet | 156.0 GB | 1000K | Yes | Reasoning | llama.cpp, DwarfStar | MIT |
| [DeepSeek V4.1 Flash (IQ2_XXS)](https://gezel.com/docs/model/deepseek-v4.1-flash-552b-q2/) | Not yet | Not yet | 365.7 GB | 1049K | Yes | Reasoning | DwarfStar | MIT |
| [Flint 1.1 (40B-A2.5B, Q4)](https://gezel.com/docs/model/flint-1.1-40b-a2.5b-q4/) | Not yet | Not yet | 25.1 GB | 262K | Yes | Coding | llama.cpp, MLX | Apache 2.0 |
| [FrogNano 2609 (4B, Q4)](https://gezel.com/docs/model/frognano-4b-2609-q4/) | Not yet | Not yet | 2.8 GB | 131K | Yes | Coding | llama.cpp | Apache 2.0 |
| [GLM 5.2 (IQ2_XXS)](https://gezel.com/docs/model/glm-5.2-754b-q2/) | Not yet | Not yet | 211.1 GB | 1049K | Yes | Reasoning | DwarfStar | MIT |
| [GLM 5.3 Flash (320B-A18B, IQ2_XXS)](https://gezel.com/docs/model/glm-5.3-flash-320b-q2/) | Not yet | Not yet | 97.6 GB | 1049K | Yes | Reasoning | DwarfStar | MIT |
| [GPT-OSS (120B, MoE, Q4)](https://gezel.com/docs/model/gpt-oss-120b-q4/) | Not yet | Not yet | 65.0 GB | 131K | Yes | Reasoning | llama.cpp, MLX, Ollama | Apache 2.0 |
| [GPT-OSS (20B, MoE, Q4)](https://gezel.com/docs/model/gpt-oss-20b-q4/) | Not yet | [70](https://gezel.com/docs/model/gpt-oss-20b-q4/#docbench) | 12.0 GB | 131K | Yes | Reasoning | llama.cpp, MLX, Ollama | Apache 2.0 |
| [Granite 4.2 (30B, Q4)](https://gezel.com/docs/model/granite4.2-30b-q4/) | Not yet | Not yet | 17.7 GB | 131K | Yes | Reasoning | llama.cpp, MLX | Apache 2.0 |
| [Granite 4.2 (3B, Q4)](https://gezel.com/docs/model/granite4.2-3b-q4/) | [44% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/granite4.2-3b-q4/#measured-results) | [67](https://gezel.com/docs/model/granite4.2-3b-q4/#docbench) | 2.2 GB | 131K | Yes | Reasoning | llama.cpp, MLX | Apache 2.0 |
| [Granite 4.2 (8B, Q4)](https://gezel.com/docs/model/granite4.2-8b-q4/) | [67% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/granite4.2-8b-q4/#measured-results) | [74](https://gezel.com/docs/model/granite4.2-8b-q4/#docbench) | 5.3 GB | 131K | Yes | Reasoning | llama.cpp, MLX | Apache 2.0 |
| [Inkling 2 Mini (26B-A3B, NVFP4)](https://gezel.com/docs/model/inkling2-mini-26b-nvfp4/) | [94% general (NVIDIA GB10)](https://gezel.com/docs/model/inkling2-mini-26b-nvfp4/#measured-results) | [86](https://gezel.com/docs/model/inkling2-mini-26b-nvfp4/#docbench) | 17.6 GB | 1049K | Yes | Everyday work | llama.cpp, MLX | Apache 2.0 |
| [Kolibri 1.1 (75B-A3B, 2-bit)](https://gezel.com/docs/model/kolibri-1.1-75b-iq2/) | Not yet | Not yet | 21.3 GB | 262K | Yes | Everyday work | llama.cpp | Apache 2.0 |
| [Laguna S 2.1 (118B-A8B, Q4)](https://gezel.com/docs/model/laguna-s-2.1-118b-q4/) | Not yet | Not yet | 96.0 GB | 262K | Yes | Coding | llama.cpp, MLX | OpenMDW 1.1 |
| [Laguna S 2.1 (118B-A8B, Q6 MLX)](https://gezel.com/docs/model/laguna-s-2.1-118b-q6/) | Not yet | Not yet | 92.0 GB | 262K | Yes | Coding | MLX | OpenMDW 1.1 |
| [Laguna S 2.1 (118B-A8B, Q8)](https://gezel.com/docs/model/laguna-s-2.1-118b-q8/) | Not yet | Not yet | 128.8 GB | 262K | Yes | Coding | llama.cpp, MLX | OpenMDW 1.1 |
| [LFM2.5 (2.6B, Q4)](https://gezel.com/docs/model/lfm2.5-2.6b-q4/) | [39% general (M4 Max)](https://gezel.com/docs/model/lfm2.5-2.6b-q4/#measured-results) | [66](https://gezel.com/docs/model/lfm2.5-2.6b-q4/#docbench) | 1.7 GB | 128K | Yes | Everyday work | llama.cpp, MLX | LFM Open 1.0 |
| [LFM2.5 (24B-A2B, Q4)](https://gezel.com/docs/model/lfm2.5-24b-a2b-q4/) | [75% general (M5 Max)](https://gezel.com/docs/model/lfm2.5-24b-a2b-q4/#measured-results) | Not yet | 13.6 GB | 128K | Yes | Everyday work | llama.cpp | LFM Open 1.0 |
| [LFM3 (1.7B, Q4)](https://gezel.com/docs/model/lfm3-1.7b-q4/) | [36% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/lfm3-1.7b-q4/#measured-results) | [63](https://gezel.com/docs/model/lfm3-1.7b-q4/#docbench) | 1.0 GB | 262K | Yes | Everyday work | llama.cpp | LFM Open 1.0 |
| [Llama 3.2 (3B, Q4)](https://gezel.com/docs/model/llama3.2-3b-q4/) | Not yet | [56](https://gezel.com/docs/model/llama3.2-3b-q4/#docbench) | 2.0 GB | 128K | Yes | Everyday work | llama.cpp, MLX, Ollama | Llama 3.2 Community |
| [MiniCPM-V 4.7 (35B-A3B, Q4)](https://gezel.com/docs/model/minicpm-v4.7-35b-a3b-q4/) | Not yet | Not yet | 22.3 GB | 262K | Yes | Everyday work | llama.cpp, MLX | Apache 2.0 |
| [MiniCPM5 (15B-A2.5B, Q4)](https://gezel.com/docs/model/minicpm5-15b-a2.5b-q4/) | [82% general (NVIDIA GB10)](https://gezel.com/docs/model/minicpm5-15b-a2.5b-q4/#measured-results) | [73](https://gezel.com/docs/model/minicpm5-15b-a2.5b-q4/#docbench) | 9.1 GB | 262K | Yes | Everyday work | llama.cpp, MLX | Apache 2.0 |
| [MiniCPM5 (1B, Q4)](https://gezel.com/docs/model/minicpm5-1b-q4/) | [0% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/minicpm5-1b-q4/#measured-results) | [41](https://gezel.com/docs/model/minicpm5-1b-q4/#docbench) | 0.7 GB | 131K | Yes | Everyday work | llama.cpp, MLX | Apache-2.0 |
| [MiniCPM5 (2B, Q4)](https://gezel.com/docs/model/minicpm5-2b-q4/) | [33% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/minicpm5-2b-q4/#measured-results) | [63](https://gezel.com/docs/model/minicpm5-2b-q4/#docbench) | 1.6 GB | 131K | Yes | Everyday work | llama.cpp, MLX | Apache-2.0 |
| [Mistral 7B Instruct (Q4)](https://gezel.com/docs/model/mistral-7b-q4/) | [12% general (M4 Max)](https://gezel.com/docs/model/mistral-7b-q4/#measured-results) | Not yet | 4.4 GB | 33K | Yes | Everyday work | llama.cpp, MLX, Ollama | Apache 2.0 |
| [Mistral Medium 3.5 (128B, Q4)](https://gezel.com/docs/model/mistral-medium-3.5-128b-q4/) | Not yet | Not yet | 74.9 GB | 262K | Yes | Reasoning | llama.cpp, MLX | MIT-Modified |
| [Muse Glimmer (30B, Q4)](https://gezel.com/docs/model/muse-glimmer-30b-q4/) | [97% general (NVIDIA GB10)](https://gezel.com/docs/model/muse-glimmer-30b-q4/#measured-results) | Not yet | 16.8 GB | 131K | Yes | Everyday work | llama.cpp | Apache 2.0 |
| [Nanbeige 4.2 (3B, Q4)](https://gezel.com/docs/model/nanbeige4.2-3b-q4/) | Not yet | [71](https://gezel.com/docs/model/nanbeige4.2-3b-q4/#docbench) | 2.7 GB | 262K | Yes | Reasoning | llama.cpp | Apache 2.0 |
| [Nemotron 3.5 Bolt (74B-A9B, 2-bit)](https://gezel.com/docs/model/nemotron3.5-bolt-74b-iq2/) | Not yet | Not yet | 22.0 GB | 262K | Yes | Reasoning | llama.cpp | OpenMDW 1.1 |
| [Nemotron 3.5 Bolt (E4B, Q4)](https://gezel.com/docs/model/nemotron3.5-bolt-e4b-q4/) | [73% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/nemotron3.5-bolt-e4b-q4/#measured-results) | [69](https://gezel.com/docs/model/nemotron3.5-bolt-e4b-q4/#docbench) | 6.2 GB | 66K | Yes | Everyday work | llama.cpp | OpenMDW 1.1 |
| [Nemotron 3.5 Lightning (30B-A3B, Q4)](https://gezel.com/docs/model/nemotron3.5-lightning-30b-q4/) | [67% general (NVIDIA GB10)](https://gezel.com/docs/model/nemotron3.5-lightning-30b-q4/#measured-results) | Not yet | 25.4 GB | 262K | Yes | Reasoning | llama.cpp, MLX | OpenMDW 1.1 |
| [Nemotron 3.5 Lightning (30B-A3B, Q8)](https://gezel.com/docs/model/nemotron3.5-lightning-30b-q8/) | [67% general (NVIDIA GB10)](https://gezel.com/docs/model/nemotron3.5-lightning-30b-q8/#measured-results) | Not yet | 35.0 GB | 262K | Yes | Reasoning | llama.cpp, MLX | OpenMDW 1.1 |
| [Nemotron 3.5 Super VL (120B-A12B, NVFP4)](https://gezel.com/docs/model/nemotron3.5-super-vl-120b-nvfp4/) | Not yet | Not yet | 76.9 GB | 262K | Yes | Reasoning | llama.cpp | OpenMDW 1.1 |
| [Nemotron-3 Nano (30B, MoE Reasoning, Q4)](https://gezel.com/docs/model/nemotron3-nano-30b-q4/) | Not yet | Not yet | 24.5 GB | 131K | Yes | Reasoning | llama.cpp, MLX | NVIDIA Open Model |
| [Nemotron-3 Super (120B-A12B, Q4)](https://gezel.com/docs/model/nemotron3-super-120b-q4/) | Not yet | Not yet | 86.1 GB | 131K | Yes | Reasoning | llama.cpp | NVIDIA Open Model |
| [Ornith 1.0 (35B, Q4)](https://gezel.com/docs/model/ornith-35b-q4/) | Not yet | Not yet | 21.2 GB | 262K | Yes | Coding | llama.cpp, MLX | MIT |
| [Ornith 1.0 (35B, Q8)](https://gezel.com/docs/model/ornith-35b-q8/) | Not yet | Not yet | 37.0 GB | 262K | Yes | Coding | llama.cpp, MLX | MIT |
| [Ornith 1.0 (9B, Q4)](https://gezel.com/docs/model/ornith-9b-q4/) | [73% general (M4 Max)](https://gezel.com/docs/model/ornith-9b-q4/#measured-results) | Not yet | 5.6 GB | 262K | Yes | Coding | llama.cpp, MLX | MIT |
| [Ornith 1.5 (35B-A3B, Q4)](https://gezel.com/docs/model/ornith1.5-35b-a3b-q4/) | [88% general (NVIDIA GB10)](https://gezel.com/docs/model/ornith1.5-35b-a3b-q4/#measured-results) | Not yet | 21.7 GB | 262K | Yes | Coding | llama.cpp, MLX | MIT |
| [Ornith 1.5 (35B-A3B, Q8)](https://gezel.com/docs/model/ornith1.5-35b-a3b-q8/) | [88% general (NVIDIA GB10)](https://gezel.com/docs/model/ornith1.5-35b-a3b-q8/#measured-results) | Not yet | 36.9 GB | 262K | Yes | Coding | llama.cpp, MLX | MIT |
| [Ornith 1.5 (9B, Q4)](https://gezel.com/docs/model/ornith1.5-9b-q4/) | [79% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/ornith1.5-9b-q4/#measured-results) | [79](https://gezel.com/docs/model/ornith1.5-9b-q4/#docbench) | 5.6 GB | 262K | Yes | Coding | llama.cpp, MLX | MIT |
| [Ornith 1.5 (9B, Q8)](https://gezel.com/docs/model/ornith1.5-9b-q8/) | [88% general (NVIDIA GB10)](https://gezel.com/docs/model/ornith1.5-9b-q8/#measured-results) | Not yet | 9.5 GB | 262K | Yes | Coding | llama.cpp, MLX | MIT |
| [Qwen 3.5 (0.8B, Q4)](https://gezel.com/docs/model/qwen3.5-0.8b-q4/) | [6% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/qwen3.5-0.8b-q4/#measured-results) | [47](https://gezel.com/docs/model/qwen3.5-0.8b-q4/#docbench) | 0.5 GB | 256K | Yes | Everyday work | llama.cpp, MLX, Ollama | Apache-2.0 |
| [Qwen 3.5 (122B-A10B, Q4)](https://gezel.com/docs/model/qwen3.5-122b-a10b-q4/) | Not yet | Not yet | 78.3 GB | 262K | Yes | Everyday work | llama.cpp, MLX | Apache 2.0 |
| [Qwen 3.5 (27B, Q4)](https://gezel.com/docs/model/qwen3.5-27b-q4/) | [91% general (AMD Radeon AI PRO R9700)](https://gezel.com/docs/model/qwen3.5-27b-q4/#measured-results) | Not yet | 17.1 GB | 262K | Yes | Everyday work | llama.cpp, MLX, Ollama | Apache 2.0 |
| [Qwen 3.5 (2B, Q4)](https://gezel.com/docs/model/qwen3.5-2b-q4/) | [24% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/qwen3.5-2b-q4/#measured-results) | [62](https://gezel.com/docs/model/qwen3.5-2b-q4/#docbench) | 1.3 GB | 256K | Yes | Everyday work | llama.cpp, MLX, Ollama | Apache 2.0 |
| [Qwen 3.5 (4B, Q4)](https://gezel.com/docs/model/qwen3.5-4b-q4/) | [55% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/qwen3.5-4b-q4/#measured-results) | [74](https://gezel.com/docs/model/qwen3.5-4b-q4/#docbench) | 2.8 GB | 256K | Yes | Everyday work | llama.cpp, MLX, Ollama | Apache 2.0 |
| [Qwen 3.5 (9B, Q4)](https://gezel.com/docs/model/qwen3.5-9b-q4/) | [79% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/qwen3.5-9b-q4/#measured-results) | [76](https://gezel.com/docs/model/qwen3.5-9b-q4/#docbench) | 5.9 GB | 262K | Yes | Everyday work | llama.cpp, MLX, Ollama | Apache 2.0 |
| [Qwen 3.8 Flash Next (180B-A6B, 4-bit)](https://gezel.com/docs/model/qwen3.8-flash-next-iq4/) | [100% general (NVIDIA GB10)](https://gezel.com/docs/model/qwen3.8-flash-next-iq4/#measured-results) | [86](https://gezel.com/docs/model/qwen3.8-flash-next-iq4/#docbench) | 93.7 GB | 262K | Yes | Everyday work | llama.cpp | Qwen Community 1.0 |
| [Qwen 3.8 Flash Next (180B-A6B, IQ2_XXS/Q2_K, DS4)](https://gezel.com/docs/model/qwen3.8-flash-next-q2/) | [97% general (NVIDIA GB10)](https://gezel.com/docs/model/qwen3.8-flash-next-q2/#measured-results) | Not yet | 147.8 GB | 262K | Yes | Everyday work | DwarfStar | Qwen Community 1.0 |
| [Qwen 3.8 Flash Next (180B-A6B, IQ3_XXS)](https://gezel.com/docs/model/qwen3.8-flash-next-iq3/) | [100% general (NVIDIA GB10)](https://gezel.com/docs/model/qwen3.8-flash-next-iq3/#measured-results) | Not yet | 82.0 GB | 262K | Yes | Everyday work | llama.cpp | Qwen Community 1.0 |
| [Qwen4 (35B-A3B, Q2)](https://gezel.com/docs/model/qwen4-35b-a3b-q2/) | [100% general (NVIDIA GB10)](https://gezel.com/docs/model/qwen4-35b-a3b-q2/#measured-results) | Not yet | 27.7 GB | 262K | Yes | Everyday work | llama.cpp | Apache 2.0 |
| [Qwen4 (35B-A3B, Q3)](https://gezel.com/docs/model/qwen4-35b-a3b-q3/) | [100% general (NVIDIA GB10)](https://gezel.com/docs/model/qwen4-35b-a3b-q3/#measured-results) | Not yet | 30.9 GB | 262K | Yes | Everyday work | llama.cpp | Apache 2.0 |
| [Qwen4 (35B-A3B, Q4)](https://gezel.com/docs/model/qwen4-35b-a3b-q4/) | [100% general (NVIDIA GB10)](https://gezel.com/docs/model/qwen4-35b-a3b-q4/#measured-results) | [85](https://gezel.com/docs/model/qwen4-35b-a3b-q4/#docbench) | 32.9 GB | 262K | Yes | Everyday work | llama.cpp, MLX | Apache 2.0 |
| [Qwen4 (35B-A3B, Q8)](https://gezel.com/docs/model/qwen4-35b-a3b-q8/) | [100% general (NVIDIA GB10)](https://gezel.com/docs/model/qwen4-35b-a3b-q8/#measured-results) | Not yet | 49.0 GB | 262K | Yes | Everyday work | llama.cpp | Apache 2.0 |
| [Ripple 65B Preview (Q4)](https://gezel.com/docs/model/ripple-65b-preview-q4/) | Not yet | Not yet | 38.8 GB | 262K | Yes | Coding | llama.cpp, MLX | Apache 2.0 |
| [Spark-X2.6 (4B, Q4)](https://gezel.com/docs/model/spark-x2.6-4b-q4/) | [73% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/spark-x2.6-4b-q4/#measured-results) | [69](https://gezel.com/docs/model/spark-x2.6-4b-q4/#docbench) | 3.5 GB | 262K | Yes | Everyday work | llama.cpp | Apache 2.0 |
| [Talkie 1930 (13B, Q4)](https://gezel.com/docs/model/talkie-1930-13b-q4/) | Not yet | Not yet | 8.6 GB | 2K | No | Everyday work | llama.cpp | Apache 2.0 |
| [Ternary Bonsai 2.5 27B (2-bit)](https://gezel.com/docs/model/ternary-bonsai-2.5-27b-q2/) | [94% general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/ternary-bonsai-2.5-27b-q2/#measured-results) | Not yet | 7.9 GB | 262K | Yes | Everyday work | llama.cpp | Apache 2.0 |
| [Ternary Bonsai 27B (2-bit)](https://gezel.com/docs/model/ternary-bonsai-27b-q2/) | Not yet | Not yet | 8.5 GB | 262K | Yes | Everyday work | MLX | Apache 2.0 |
| [Underdog Saluki 1.0 (27B, IQ2 mix)](https://gezel.com/docs/model/underdog-saluki-27b-iq2-mix/) | [19/22 general (NVIDIA GeForce RTX 5070 Ti Laptop GPU)](https://gezel.com/docs/model/underdog-saluki-27b-iq2-mix/#measured-results) | Not yet | 7.9 GB | 262K | Yes | Everyday work | llama.cpp | Apache 2.0 |

## Image models (15)

Models Gezel can use to draw pictures, icons and illustrations. Gezel works out what each one needs from its files and offers only the ones your machine can run.

| Model | Size | Commercial use | License |
| --- | --- | --- | --- |
| [Animagine XL 4.0](https://huggingface.co/cagliostrolab/animagine-xl-4.0) | 6.9 GB | Yes | Fair AI 1.0-SD |
| [FLUX.2 Klein 4B (Q4)](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) | 2.5 GB | Yes | Apache 2.0 |
| [Iris 3B (F32)](https://huggingface.co/speridlabs/iris-3b) | 12.0 GB | Yes | Apache 2.0 |
| [Krea 2 Turbo (Q4)](https://huggingface.co/krea/Krea-2-Turbo) | 7.5 GB | No | Krea 2 Community |
| [Krea 2 Turbo (Q6)](https://huggingface.co/krea/Krea-2-Turbo) | 10.6 GB | No | Krea 2 Community |
| [Krea 2 Turbo (Q8)](https://huggingface.co/krea/Krea-2-Turbo) | 13.7 GB | No | Krea 2 Community |
| [Ming Image 0.1 Design (BF16)](https://huggingface.co/inclusionAI/Ming-Image-0.1-Design) | 12.3 GB | Yes | MIT |
| [Ming Image 0.2 Design (Q8)](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) | 6.5 GB | Yes | MIT |
| [MOSS-Image SFT (Q4)](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT) | 3.3 GB | Yes | Apache 2.0 |
| [Qwen Image Edit 2511 (Q4)](https://huggingface.co/Qwen/Qwen-Image-Edit-2511) | 13.2 GB | Yes | Apache 2.0 |
| [SD-Turbo](https://huggingface.co/stabilityai/sd-turbo) | 5.2 GB | Yes | Stability Community |
| [SDXL Lightning (4-step)](https://huggingface.co/ByteDance/SDXL-Lightning) | 6.9 GB | Yes | OpenRAIL++ |
| [SDXL Turbo](https://huggingface.co/stabilityai/sdxl-turbo) | 6.9 GB | No | Stability NC Research |
| [Stable Diffusion 1.5](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5) | 4.3 GB | Yes | OpenRAIL-M |
| [Stable Diffusion XL 1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) | 6.9 GB | Yes | OpenRAIL++-M |

## Video models (10)

Models that turn a prompt or a picture into a short clip. Gezel works out what each one needs from its files and offers only the ones your machine can run.

| Model | Size | Longest clip | Commercial use | License |
| --- | --- | --- | --- | --- |
| [LingBot-Video 1.3B](https://huggingface.co/robbyant/lingbot-video-dense-1.3b) | 7.3 GB | 5 s | Yes | Apache 2.0 |
| [LTX-2 (19B, video + audio)](https://huggingface.co/Lightricks/LTX-2) | 92.1 GB | 11 s | Yes | LTX-2 Community |
| [LTX-2.3 (22B, video + audio)](https://huggingface.co/Lightricks/LTX-2.3) | 94.9 GB | 11 s | Yes | LTX-2 Community |
| [LTX-2.3 distilled (22B, video + audio)](https://huggingface.co/Lightricks/LTX-2.3) | 94.9 GB | 11 s | Yes | LTX-2 Community |
| [LTX-2.3 Distilled (Q4)](https://huggingface.co/unsloth/LTX-2.3-GGUF) | 25.6 GB | 10 s | Yes | LTX-2 Community |
| [LTX-Video 0.9.7 dev (13B)](https://huggingface.co/Lightricks/LTX-Video-0.9.7-dev) | 47.6 GB | 11 s | Yes | LTX Open Weights |
| [LTX-Video 0.9.8 distilled (13B)](https://huggingface.co/Lightricks/LTX-Video-0.9.8-13B-distilled) | 47.6 GB | 11 s | Yes | LTX Open Weights |
| [Wan 2.2 TI2V-5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B-Diffusers) | 34.2 GB | 5 s | Yes | Apache 2.0 |
| [Wan 2.2 TI2V-5B (Q8)](https://huggingface.co/QuantStack/Wan2.2-TI2V-5B-GGUF) | 12.9 GB | 5 s | Yes | Apache 2.0 |
| [Wan 2.2 TI2V-5B Turbo (Q4)](https://huggingface.co/hum-ma/Wan2.2-TI2V-5B-Turbo-GGUF) | 8.5 GB | 5 s | Yes | Apache 2.0 |
