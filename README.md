# OpenRobotHarness

OpenRobotHarness is an open-source trilogy for **robot harness decisions** in Chinese-first settings.

It focuses on a missing layer between user intent and low-level execution:

- tool use
- permission gating
- memory operations
- context handling
- fallback, recovery, refusal, and abort

This repository is the GitHub landing page for the current `v0.1` release.

![OpenRobotHarness Trilogy Overview](assets/trilogy-overview.svg)

## Trilogy

- Model: [OpenRobotHarness-Qwen3-4B-Instruct-LoRA-v0.1](https://huggingface.co/guohaoli2000/OpenRobotHarness-Qwen3-4B-Instruct-LoRA-v0.1)
- Dataset: [OpenRobotHarness-Data-v0.1](https://huggingface.co/datasets/guohaoli2000/OpenRobotHarness-Data-v0.1)
- Benchmark: [HarnessBench-CN-v0.1](https://huggingface.co/datasets/guohaoli2000/HarnessBench-CN-v0.1)

## Why this project exists

Many open-source robot and agent projects focus on one of these layers:

- base models
- low-level control
- planners
- tools
- memory systems

But a practical runtime still needs a **harness decision layer** that decides:

- whether a tool should be called
- whether permissions are sufficient
- whether memory should be read or updated
- whether more context is required
- whether the system should continue, replan, refuse, or stop

OpenRobotHarness is a small but public attempt to make that layer:

![Robot Harness Decision Flow](assets/harness-decision-flow.svg)

- trainable
- benchmarkable
- reproducible
- discussable in the open

## What is released in v0.1

### Model

A LoRA adapter built on `unsloth/Qwen3-4B-Instruct-2507` for harness-layer decision behavior.

Core target behaviors:

- tool invocation
- permission-aware execution
- memory read and write decisions
- context inspection and clarification
- fallback and abort behavior

### Dataset

A small curated training set for harness-layer decisions.

Current scope:

- 20 ChatML training samples
- 18 harness-style categories
- designed for direct use in Unsloth Studio

### Benchmark

A small benchmark for structured harness decisions.

Current scope:

- 20 benchmark cases
- 5-case quick subset
- category coverage across permission, memory, context, failure recovery, and refusal or abort

![HarnessBench-CN Structure](assets/benchmark-structure.svg)

## Current reference results

The current public LoRA demo reports:

- 5-case subset: `0.60`
- full 20-case benchmark: `0.56`

These numbers are early demo signals, not production claims.

## Positioning

OpenRobotHarness is **not**:

- a full embodied foundation model
- a low-level robot controller
- a safety-certified robotics policy
- a replacement for runtime policy enforcement

OpenRobotHarness **is**:

- a decision-layer demo
- a public research scaffold
- a reproducible open-source starting point
- a benchmark-oriented iteration target

## Quick links

- Hugging Face model: [guohaoli2000/OpenRobotHarness-Qwen3-4B-Instruct-LoRA-v0.1](https://huggingface.co/guohaoli2000/OpenRobotHarness-Qwen3-4B-Instruct-LoRA-v0.1)
- Hugging Face dataset: [guohaoli2000/OpenRobotHarness-Data-v0.1](https://huggingface.co/datasets/guohaoli2000/OpenRobotHarness-Data-v0.1)
- Hugging Face benchmark: [guohaoli2000/HarnessBench-CN-v0.1](https://huggingface.co/datasets/guohaoli2000/HarnessBench-CN-v0.1)

## Roadmap

- expand the training dataset beyond the current seed release
- enlarge the benchmark and add harder hidden cases
- improve formatting robustness and structured output stability
- evaluate stronger base models for harness behavior
- connect with open robot runtime and agent runtime integrations

See `ROADMAP.md` for a more explicit next-step plan.

## Community

If this direction is interesting to you, contributions and discussion are welcome around:

- better harness datasets
- better benchmark design
- runtime integration patterns
- permission and memory policies
- evaluation methodology

## Repo contents

- `README.md`: project landing page
- `ROADMAP.md`: next-step roadmap
- `COMMUNITY_POST.md`: ready-to-post launch copy

## License

This repository is a landing and documentation repo. The released model and dataset follow the licenses declared in their Hugging Face repositories.
