# Qwen3.5-9B Humanlike Chat LoRA (`humanlike-lora`)

A lightweight **83 MB GGUF LoRA adapter** and its **~941-conversation distilled dataset**, trained to give [`Qwen3.5-9B`](https://huggingface.co/Qwen/Qwen3.5-9B) natural, casual, humanlike texting cadence—eliminating stiff AI assistant phrasing, bullet-point lecturing, and robotic politeness while preserving full instruction-following and character roleplay via system prompts.

---

## Included Files

| File | Description |
| :--- | :--- |
| `humanlike-lora.gguf` | **83 MB GGUF LoRA adapter** (`val_loss: 2.139`) — natural casual texting cadence with strong coherence. |
| `humanlike-dataset.zip` | Archive containing the filtered multi-turn `train.jsonl` and `val.jsonl` splits (~941 clean conversations in `ChatML` format). |

---

## Models

| Role | Model |
| :--- | :--- |
| Base model | [Qwen/Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B) |
| Teacher (distillation) | [LessThanThreeAI/Qwen3.8-27B-Humanlike-Chat-2.0](https://huggingface.co/LessThanThreeAI/Qwen3.8-27B-Humanlike-Chat-2.0) |

---

## How It Was Built

This adapter was built end-to-end on local consumer AMD hardware (**AMD Ryzen 9 6900HX / Radeon 680M iGPU, 24 GB unified RAM**) with zero cloud API dependencies:

1. **Seed Opener Generation:** Generated diverse, everyday user text-message openers across broad daily-life topics (work, food, travel, relationships, tech, late-night thoughts, humor, and venting) using **`Qwen3.8-27B`**, deduplicated and filtered for natural phrasing.
2. **Teacher Distillation:** Served [**`Qwen3.8-27B-Humanlike-Chat-2.0`**](https://huggingface.co/LessThanThreeAI/Qwen3.8-27B-Humanlike-Chat-2.0) via `llama.cpp` (`llama-server`) to distill ~1,000 multi-turn conversations (`3–6` turns each) with realistic pacing, contractions, and casual brevity.
3. **Quality Filtering & Formatting:** Stripped residual AI clichés, reasoning tags, and markdown lists, formatted conversations into clean `ChatML` turns, and split into `train.jsonl` and `val.jsonl`.
4. **ROCm QLoRA Fine-Tuning & GGUF Export:** Fine-tuned `Qwen3.5-9B` in 4-bit NF4 QLoRA (`r=16`, `lora_alpha=32`, `max_grad_norm=0.3`) inside a ROCm 7.2.4 PyTorch container (`HSA_OVERRIDE_GFXVERSION=10.3.0`), targeting standard attention and MLP projections (`q_proj`, `k_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj`, `down_proj`) while excluding sensitive Gated DeltaNet state-space gates (`ssm_alpha`, `ssm_beta`), then converted the adapter to GGUF via `llama.cpp`'s `convert_lora_to_gguf.py`.

---

## Quickstart Usage (`llama.cpp`)

Designed for the base [**`Qwen3.5-9B`**](https://huggingface.co/Qwen/Qwen3.5-9B) model in GGUF format.

### Run With `llama-server`
```bash
llama-server \
  -m /models/Qwen3.5-9B-Q4_K_M.gguf \
  --lora /models/adapters/humanlike-lora.gguf \
  --reasoning-budget 0 \
  --host 0.0.0.0 --port 8080 \
  -ngl 99 -fa on -c 8192
```

Dialing LoRA Strength (`--lora-scaled`)

Adjust how subtle or strong the casual texting cadence is without retraining:
```bash
--lora-scaled /models/adapters/humanlike-lora.gguf 0.85
```

Steering Characters via System Prompt

Because the adapter internalizes natural human pacing and phrasing across general topics, you can pass any character or persona system_prompt and it will adopt the voice naturally without sounding like an AI assistant.

License

- MIT License (see `LICENSE`) for the LoRA adapter weights and distilled dataset; please respect the upstream [Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B) model license terms.
