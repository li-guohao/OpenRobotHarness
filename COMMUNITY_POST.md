# Community Post Draft

We are releasing **OpenRobotHarness v0.1**, an open-source trilogy for **robot harness decisions** in Chinese-first settings.

What is included:

- a LoRA model for harness-layer decision behavior
- a small curated training dataset
- a public benchmark for permission, memory, context, recovery, and refusal or abort

Project links:

- Model: https://huggingface.co/guohaoli2000/OpenRobotHarness-Qwen3-4B-Instruct-LoRA-v0.1
- Dataset: https://huggingface.co/datasets/guohaoli2000/OpenRobotHarness-Data-v0.1
- Benchmark: https://huggingface.co/datasets/guohaoli2000/HarnessBench-CN-v0.1

Why this matters:

Open-source projects have many tools, planners, and base models, but still lack public work on the **harness decision layer** that decides:

- when to call tools
- when permissions are insufficient
- when memory should be read or updated
- when more context is needed
- when the system should continue, replan, refuse, or stop

OpenRobotHarness is a small but public step toward making that layer trainable, benchmarkable, and reproducible.

Current public reference result:

- 5-case subset: 0.60
- full 20-case benchmark: 0.56

This is a `v0.1` demo release, not a production claim.

If you are interested in robot runtimes, agent harnesses, permission-aware tool use, memory-aware decision models, or benchmark design, feedback and collaboration are welcome.
