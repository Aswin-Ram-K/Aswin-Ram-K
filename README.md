# Aswin Ram Kalugasala Moorthy

**AI Systems Engineer · Agent Infrastructure · LLM Inference & Evaluation**

I build agent runtimes and inference gateways in Rust, TypeScript and Python. I focus on what happens when a tool fails, a worker restarts or a model returns a plausible decision that it has no permission to execute.

**Start here** · [Run a seven-test review example](https://github.com/Aswin-Ram-K/alchemarch-proofbook) · [Inspect a merged gateway fix](https://github.com/ranxianglei/billion-context/pull/5696) · [Compare 64 paired model decisions](https://huggingface.co/Zer0-Null/qwen3.5-4b-reflex-lora-r32)

Currently based in Chicago, relocating to India in January 2027. Open to full-time AI systems, infrastructure, and engineering roles from **February 1, 2027** (Chennai, Bengaluru, or India-eligible remote).

[LinkedIn](https://www.linkedin.com/in/aswin-ram-km/) · [Hugging Face](https://huggingface.co/Zer0-Null) · [Research / ORCID](https://orcid.org/0009-0009-9505-3546)

## Selected public work

| Work | Focus |
|---|---|
| [Reflex 4B — Qwen3.5 LoRA adapter](https://huggingface.co/Zer0-Null/qwen3.5-4b-reflex-lora-r32) | Experimental structured-decision adaptation. The paired 64-case evaluation documents both improvements and major regressions; no aggregate accuracy improvement is claimed. |
| [Herder agent orchestration](https://github.com/Aswin-Ram-K/herder-agent-orchestration) | Multi-agent coordination and operator-visible handoffs in terminal workspaces. |
| [yt-extract](https://github.com/Aswin-Ram-K/yt-extract) | Deterministic multimodal preprocessing: scene selection, audio features and optional OCR; no LLM inference required by the extraction pipeline. |
| [Research publications](https://orcid.org/0009-0009-9505-3546) | Independent experimental work in LLM systems and evaluation; preprints are not peer reviewed. |

### A result worth discussing

Reflex is an experiment in trade-offs, not a victory lap: in one paired evaluation, the adapter yielded 37/64 accepted decisions versus 42/64 for the base model, with no statistically established aggregate difference. Median decision latency was 1,144 ms versus 2,983 ms under those test conditions. The adapter improved abstention and refusal slices but regressed on recovery and unseen-tool cases. The training checkpoint revision is not established. See the [model card](https://huggingface.co/Zer0-Null/qwen3.5-4b-reflex-lora-r32) for the actual evidence and limitations.

### Open-source contributions

- [billion-context #5696](https://github.com/ranxianglei/billion-context/pull/5696) — merged fix for model-scoped gateway rate-limit handling; PR documents 60 focused hermetic tests and the remaining unverified live integration test.
- [worldmonitor #8549](https://github.com/koala73/worldmonitor/pull/8549) — merged browser-crash reporting and test observability improvements; PR documents 32 reporter unit tests and live configuration checks; the change reports crashes rather than claiming to fix their underlying cause.

## Current engineering interests

- Agent runtimes, orchestration and durable workflow recovery
- Typed state, permission boundaries and auditable execution
- Local and cloud LLM inference, model routing and evaluation
- Developer infrastructure, reliable testing and observability

**Languages:** Rust · TypeScript · Python  
**Tools and systems:** Linux · Docker · FastAPI · PostgreSQL · SQLite · GitHub Actions

[Alchemarch engineering notes](https://github.com/Aswin-Ram-K/alchemarch-proofbook/blob/main/RECORD.md) document a private project through scoped case studies. The runnable examples use fictional data. I welcome technical walkthroughs for engineering teams and prospective funding partners.
