+++
date = '2026-12-10T02:59:29-06:00'
tags = ["ai", "llm", "pi-coding-agent"]
title = "It's cramming time! Coding with Qwen4-35B-A3B in 16GB VRAM"
+++

## Qwen4-35B-A3B

`Qwen4-35B-A3B` was released this week, and it's replacing [unsloth/gemma-4-12B-it-qat:Q4_K_XL](https://huggingface.co/unsloth/gemma-4-12B-it-qat-GGUF) as my go-to local LLM. I've been fond of the Qwen model family since I first started exploring [Local AI Tools](/posts/ai-tooling-at-the-terminal/) with Qwen2.5, so I was interested in seeing if I could tune my configuration to get it running at an acceptable speed.

My graphics card has 16GB of VRAM, so while I've been able to run some dense models, 12B parameters has been my ceiling. Most of my success with local LLMs has been with the Qwen family, but `Qwen3.5-9B` was the last one I was able to get running well. `Qwen4-35B-A3B` is a Mixture of Experts (MoE) model, and while Qwen has released MoE models before, this is the first time I've gotten a model of this size running, and it's thanks to the options llama.cpp has added for specifying what gets handled by GPU/VRAM vs CPU/RAM when using MoE models.

### Quantization

I'll never have a GPU with enough VRAM to fit an entire base model's weights, so I looked at the two most popular quantized model sets from [ISTA-DASLab](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) and [unsloth](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF). I went with ISTA-DASLab's **IQ3_XXS** quant, due to its published quality benchmark being within noise of the base model.

## llama.cpp Options

llama.cpp has added a lot of new [option flags](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) since I last explored it. After much tuning and many llama-server restarts, here's the full command I settled on:

```bash
llama-server \
  --gpu-layers 99 \             # non-expert weights on the GPU/VRAM
  --cpu-moe \                   # expert weights on the CPU/RAM
  --moe-cache-mib 2048 \        # GPU cache size for experts
  --moe-cache-cpu-share 0.25 \  # process 1/4 of the cache misses on CPU
  --load-mode none \            # pin MoE weights in RAM
  --flash-attn on \             # flash attention; faster & lower memory
  --batch-size 2048 \           # explicit default
  --ubatch-size 2048 \          # 4x default; faster prompt processing
  --cache-type-k q8_0 \         # quantize KV cache
  --cache-type-v q8_0 \         # quantize KV cache
  --threads 12 \                # number of threads for CPU work
  --parallel 1 \                # synchronous processing; 1 KV cache
  --jinja \                     # use model's built-in chat template
  --spec-type draft-mtp \       # enable speculative decoding
  --spec-draft-n-max 3 \        # explicit default
  --ctx-size 256000 \           # 256K context window
  --model Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00001-of-00002.gguf # model
  --ple Qwen4-35B-A3B-ngram-Q8_0.gguf # speculative decoding module
  --mmproj mmproj-Qwen4-35B-A3B-BF16.gguf # enable image processing
```

This results in:

- Non-expert weights used in every request are on GPU/VRAM.
- Expert weights are on CPU/RAM, with the most commonly used experts cached in 2GB of VRAM.
- Key/value cache lives on the GPU/VRAM.
- Speculative decoding is handled by GPU/VRAM.
- The ngram table used in Multi-Token Prediction (MTP) is read from disk. **This should live on an SSD.**

So while the model itself is nearly as large as my total available VRAM, almost everything except for the least-used expert weights fits in VRAM on the GPU.

## Results

### Performance

> ...I was interested in seeing if I could tune my configuration to get it running at an acceptable speed.

Good news, me: we did it! With this configuration, I'm seeing:

- 14.5GB of VRAM used by llama.cpp
- 25.5GB of RAM used by llama.cpp
- GPU/CPU stay under 60°C, even during longer tasks. Dense models running 100% on the GPU often reach 80°C.
- Prompt processing is usually in the 2,000-2,400 tokens/sec range.
- Token generation hovers around ~110 tokens/sec.

### Capability

A few months back, I put together a bash script called [pitain](https://github.com/kcboschert/pitain), which made it easy to run [pi](https://pi.deb) in multiple project containers with a shared llama.cpp instance (1 pi container per project; 1 llama.cpp container total, which they all talk to). I had been meaning to make this a real command-line utility, so I had Qwen4 attempt this as its first task. After about 30 minutes of plan -> review -> implement -> review, I had a new Go CLI version of pitain.

Now that I'd had a taste, I couldn't stop there. Qwen then knocked out several other TODOs in this project:

- Fixed 3 small bugs that were present in the original bash script and Qwen carried into the Go port.
- Embedded runtime assets (compose.yaml for launching containers) into the binary for easy distribution via a single file.
- Dropped the custom bash install script in favor of the idiomatic `go install ...`.
- Added a `llamacpp_presets_file` and configured a [presets.ini](https://github.com/ggml-org/llama.cpp/blob/master/docs/preset.md) file so llama.cpp in router mode loads models with their specific config options.

The local LLM game has changed.
