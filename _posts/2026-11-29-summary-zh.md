---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 4 条内容中筛选出 2 条重要资讯。

---

**AI 与计算机基础**
1. [长上下文推理的计算开销](#item-ai-foundations-1) ⭐️ 6.0/10

**AI 产品工程**
1. [代码生成式 AI 插图比位图图像模型更实用](#item-tech-blog-1) ⭐️ 8.0/10

---

## AI 与计算机基础

<a id="item-ai-foundations-1"></a>
### [长上下文推理的计算开销](https://machinelearningmastery.com/long-context-inference/) ⭐️ 6.0/10

该文简要指出：当大语言模型（LLM）处理长上下文（例如 N 个 token 的输入）时，预填充（prefill）阶段的自回归注意力需计算一个 N×N 注意力分数矩阵的上三角部分，其计算复杂度为 O\(N²\)，导致显存和时间开销急剧上升。文中提及‘KV 缓存’（Key-Value cache）是存储已计算的键向量和值向量以加速后续生成的关键机制，但未定义或展开说明；也提到‘分块预填充’（chunked prefill）是一种缓解 O\(N²\) 开销的策略，即将长输入切分为小块依次处理。

rss · Machine Learning Mastery · 11月28日 22:06

**「学习价值」** 你能建立对 LLM 推理中‘预填充阶段’与‘解码阶段’的区分意识，并理解为什么长输入会导致显存和计算瓶颈；同时能将线性代数中的矩阵维度（如 N×N）与实际模型行为（如注意力计算量）联系起来，为后续学习 PyTorch 中 torch.einsum 或自定义 attention 实现打下直观基础。

**「先修知识」** 需已掌握 Python 基础、PyTorch 张量操作（如 torch.bmm）、以及 Transformer 中标准缩放点积注意力的公式（QKᵀV）；若尚未学过 KV 缓存概念（即在生成时复用历史 token 的 K/V 而非重复计算），应先阅读《Attention Is All You Need》第 3.2.1 节或 Hugging Face 的 Transformers 文档中关于 past\_key\_values 的说明。

**「动手练习」** 用 PyTorch 手动构造一个形状为 \(1, 8, 64\) 的 Q 矩阵和 \(1, 8, 64\) 的 K 矩阵（模拟 batch=1、seq\_len=8、d\_k=64），计算 QKᵀ 得到注意力分数矩阵，再用 torch.tril\(\) 提取下三角（含对角线）以模拟因果掩码，最后统计非零元素个数——验证其等于 8×\(8+1\)/2 = 36，从而直观理解 O\(N²\) 的来源。

**标签**: `#LLM inference`, `#attention mechanism`, `#KV cache`, `#beginner-friendly gap`

---

## AI 产品工程

<a id="item-tech-blog-1"></a>
### [代码生成式 AI 插图比位图图像模型更实用](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 8.0/10

rss · Simon Willison · 11月28日 17:45

**「背景」** 传统 AI 图像模型（如 DALL-E、Midjourney）直接输出不可编辑的位图，导致文字失真、图层失控、细节模糊且难以迭代；而 2026 年下半年涌现的前沿大语言模型（如 Gemini 4 Neon、Claude Opus 5.5）虽仅输出文本，却能生成 SVG、HTML 或 Blender 脚本等可执行代码，从而支持精确编辑、字体保真与工具链集成。

**「方案」** 作者以 Kakapo 保护项目海报为例，用 Gemini 4 Neon 在 AI Studio 中多次迭代生成 SVG：先检索真实数据并构建 1970 年代风格视觉结构，再逐轮修正面部写实性、文字适配药丸形状等细节；最终产出的 SVG 可直接在 Inkscape 或 Illustrator 中修改任意图层、调整字体或重排布局。该方法还扩展至 HTML/CSS 可视化、WebGPU 着色器甚至 Blender 3D 建模脚本——只要输出是磁盘文件或可执行代码，就天然支持版本控制、自动化测试与下游工具链（如设计系统平台 Claude Design）。相比之下，位图模型即使引入标注编辑（如 Ideogram 4.0 的 JSON 框选），仍无法提供同等粒度的元素级控制和可维护性。

**「启示」** 当目标是解释性图表、可编辑 UI 组件、游戏资产或演示文稿等需长期维护的视觉交付物时，让 LLM 生成可执行代码而非位图，本质上是将视觉设计重新锚定在软件工程范式上——其优势不在于‘画得更像’，而在于‘改得更准、复用得更稳、集成得更深’。

**「价值路径」** 该案例锻炼产品工程中的‘集成’能力：选择输出格式即选择集成边界。下一步可尝试用本地运行的 Claude Opus 5.5 生成 SVG，并导入 Figma 插件验证实时预览与样式同步。

**标签**: `#visual-design`, `#code-generation`, `#model-selection`, `#maintainability`, `#fallback-design`

---