---
title: "Scalpel: Recovery-Aware Layer Pruning for Vision-Language Models"
excerpt: "Iterative layer pruning for VLMs compressing 28 decoder layers to 19 with 43.5% higher throughput and only 0.36% accuracy drop (100+ GitHub Stars)."
collection: portfolio
---

- **GitHub**: [https://github.com/freeai-org/Scalpel](https://github.com/freeai-org/Scalpel) (100+ Stars)
- **Timeline**: 2026.06 – 2026.07

面向多模态模型的恢复感知迭代逐层剪枝方案。基于生成评测与 logits 分布漂移逐轮定位低风险解码层，删除单层后通过字段加权知识蒸馏恢复结构化 JSON 输出能力，最终将语言解码器从 28 层压缩至 19 层，在核心结构化识别宏字段精度仅降 0.36% 的情况下实现推理吞吐提升 43.5%。
