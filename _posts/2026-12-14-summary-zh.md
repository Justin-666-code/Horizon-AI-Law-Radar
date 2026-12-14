---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> 从 3 条内容中筛选出 1 条重要资讯。

---

**AI 产品工程**
1. [vLLM Ascend 在 Atlas 950 上服务 DeepSeek-V4.1-Flash 的 MoE 推理优化](#item-tech-blog-1) ⭐️ 8.0/10

---

## AI 产品工程

<a id="item-tech-blog-1"></a>
### [vLLM Ascend 在 Atlas 950 上服务 DeepSeek-V4.1-Flash 的 MoE 推理优化](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash) ⭐️ 8.0/10

rss · vLLM Blog · 12月14日 00:00

**「背景」** DeepSeek-V4.1-Flash 是含 384 个路由专家的稀疏 MoE 模型，其推理瓶颈集中在专家并行（EP）调度与通信开销上；传统 DEP8 配置下，单 NPU 需承载 49 个专家，导致 MegaMoE 阶段耗时高达 18.16 ms/步，严重拖累解码吞吐。

**「方案」** 作者将专家并行度从 DEP8 扩展至 DEP64（64 NPUs 各托管 7 个专家），使 MegaMoE 单步耗时降至 5.06 ms，解码步长整体压缩 35%（30.13→15.80 ms），每 NPU 吞吐提升 93.7%；该收益主要来自三类协同优化：一是框架层——通过 CPU 线程绑定 NUMA 节点降低提交抖动、细粒度 TP 切分注意力输出与 LM 头权重以减少冗余计算与通信；二是硬件感知内核——在 Ascend 950DT 的 Cube/Vector 双核架构上，用 W4A4 量化+MXFP4 直接流水传递实现 GMM1→GMM2 融合，避免中间反量化；三是通信原语升级——采用 URMA 零拷贝远程写入与 Data-as-Flag 就绪检测，让专家输出 tile 到达即参与归约，重叠计算与传输。

**「启示」** MoE 推理性能的瓶颈迁移路径清晰：当专家本地化程度提高（EP 变宽），计算瓶颈让位于通信与调度开销；此时真正的加速来自软硬协同——不是单纯增加设备，而是让量化格式、内存布局、核间流水与互连原语形成闭环约束。

**标签**: `#model-serving`, `#mixture-of-experts`, `#hardware-aware-optimization`, `#latency-profiling`, `#distributed-inference`

---