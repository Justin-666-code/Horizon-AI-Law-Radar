---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 28 条内容中筛选出 6 条重要资讯。

---

**AI 研究前沿**
1. [NoteTaker：学习如何记笔记](#item-ai-research-1) ⭐️ 9.0/10
2. [Agentic 几何感知](#item-ai-research-2) ⭐️ 8.0/10

**AI 产品工程**
1. [Qwen4-35B-A3B 在 vLLM 中的首日支持：稀疏注意力与零错配 RL 工程实践](#item-tech-blog-1) ⭐️ 8.0/10

**AI 产品与产业**
1. [Gemini API 推出对话中系统指令与工具动态更新功能](#item-tech-news-1) ⭐️ 8.0/10
2. [Hugging Face Transformers v5.26.0 发布：正式支持 Qwen4、Qwen4 MoE 等多模态模型](#item-tech-news-2) ⭐️ 7.0/10

**AI × 法律 × 公共治理**
1. [欧盟委员会就《数字服务法》实施效果启动法定证据征集](#item-law-governance-1) ⭐️ 7.0/10

---

## AI 研究前沿

<a id="item-ai-research-1"></a>
### [NoteTaker：学习如何记笔记](https://arxiv.org/abs/2612.06319v1) ⭐️ 9.0/10

该研究聚焦于大模型在任务流中通过经验积累可复用知识的能力局限，提出 NoteTaker 方法：训练一个专用的 9B 参数“笔记本模型”，在 AppWorld、ALFWorld 和 MiniGrid 的 40 任务流上，以因果奖励归因（即仅对后续能影响的任务给予信用）优化自由文本形式的笔记更新策略；在 Qwen3.5-9B 作为任务求解器的设定下，平均留出任务成功率从 33.6%提升至 53.8%，显著优于未训练基线及更大规模的笔记本模型。

rss · arXiv CS.AI + CS.CL · 12月3日 18:59

**「初学者桥梁」** 问题本质是：模型做完一个任务后，该把哪些经验写进“笔记本”里，才能真正帮到后面的任务？你需要理解监督微调（SFT）、强化学习中的奖励信号设计、以及任务流（task stream）与跨任务泛化的基本概念；一个现实的入门点是复现其 SFT 阶段——用公开的 AppWorld 轨迹数据构造教师生成的笔记更新样本，并在本地 9B 模型上微调。

**「方法」** NoteTaker 采用两阶段训练：先用教师生成的笔记更新数据进行监督微调（SFT），再在短任务流上用强化学习优化，其中每个笔记更新的奖励仅来自它能因果影响的后续任务的成功信号（而非当前或下一任务的即时奖励）；论文在三个具身环境上报告了明确的消融实验，证实因果累积奖励比轨迹结局奖励和下一任务奖励更有效，且提升可复现、可迁移。

**「相关性」** AI 本科生应关注 NoteTaker，因为它清晰揭示了一个关键能力边界：当前 LLM 无法自发识别并提炼跨任务通用的经验知识，必须通过显式的、因果对齐的奖励机制来训练记忆更新策略，这对设计可演化的智能体系统具有直接的产品可行性启示。

**「局限性」** 原文未声明具体局限，也未报告在非具身、纯语言推理任务（如 MMLU 或 GSM8K）上的效果，且所有实验均依赖外部任务求解器（Qwen3.5-9B）提供动作与反馈，未端到端联合训练。

**标签**: `#experiential\_learning`, `#memory\_augmentation`, `#reward\_design`, `#embodied\_reasoning`, `#reproducible\_rl`

---

<a id="item-ai-research-2"></a>
### [Agentic 几何感知](https://arxiv.org/abs/2612.06322v1) ⭐️ 8.0/10

该研究针对野外采集图像和视频中 3D 结构与运动恢复（即几何感知）的鲁棒性问题，提出将推理过程重构为测试时动态程序合成，由编码代理（coding agent）按需组合现有几何方法。作者使用现成的编码代理，以自然语言任务描述和预置几何工具库为输入，在无需任务特定训练的情况下为每个样本生成并执行定制化程序。在涵盖相机/物体位姿估计、点跟踪和视图合成等 12 个任务的 16 个基准设置中，该方法在 15 项上超越最强基线，最高精度提升达 5.8 倍。

rss · arXiv CS.AI + CS.CL · 12月3日 18:59

**「初学者桥梁」** 几何感知就是从 2D 图像或视频里算出 3D 空间中相机怎么放、物体怎么动——比如手机 AR 里识别桌面并放一个虚拟杯子。你需要理解基本的计算机视觉概念（如特征点、投影模型）和编程思维（函数调用、条件判断），但不需要会训练神经网络；一个现实的入门点是用 Python 调用 OpenCV 中的 PnP 求解器或 RANSAC，手动组合两三个几何模块来处理一张含遮挡的图像。

**「方法」** 该工作不修改任何几何模型参数，而是将测试阶段的推理建模为程序合成任务：一个现成的编码代理（如微调过的代码大模型）接收输入图像/视频、自然语言任务指令及一组封装好的几何工具（如基础矩阵估计、三角测量、光流跟踪），自动生成并运行 Python 程序。实证证据来自 12 个公开 3D 视觉任务上的系统性评测，报告了 16 个具体基准设置下的数值结果（如相对位姿误差降低、跟踪成功率提升），明确区分了代理生成的可执行程序（实现）与作者对程序模式的观察性分析（解释）。

**「相关性」** AI 本科生应关注该工作，因为它清晰揭示了一个关键能力边界：当前端到端深度模型在‘野外’输入下易失效，而测试时程序合成能通过显式几何工具调用和中间结果检查实现错误定位与策略切换，这对构建可部署的 3D 感知产品（如机器人导航、工业质检）具有直接可行性启示。

**「局限性」** 原文未提供工具接口定义、代理提示工程细节或基准评估的统计显著性检验，且所有结果均基于单一编码代理实例，未验证不同代理或工具集下的泛化稳定性。

**标签**: `#test-time adaptation`, `#geometric computer vision`, `#program synthesis`, `#tool-augmented agents`, `#3D perception`

---

## AI 产品工程

<a id="item-tech-blog-1"></a>
### [Qwen4-35B-A3B 在 vLLM 中的首日支持：稀疏注意力与零错配 RL 工程实践](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 是首个开源的千万级上下文 MoE 模型，含 350 亿总参数但仅 30 亿激活参数，另含 200 亿 N-gram 嵌入表和 20 亿 MTP 模块。传统全层 BF16 KV 缓存下，100 万 token 上下文需 80 GiB 显存，远超单卡容量；同时，小活跃参数量使 CPU 调度、核函数启动与采样等非计算开销在解码延迟中占比显著上升。

**「方案」** vLLM 通过四重协同优化实现单卡 1M 上下文支持：其一，采用 Qwen 原生训练的 NVFP4 稀疏注意力（QSA），仅 10 层保留 KV 缓存，配合 Gated DeltaNet 固定状态压缩，将 KV 内存压至 8 GiB（较 BF16 降为 1/10）；其二，将 20B N-gram 表置于主机内存，利用侧流异步加载，避免 GPU 显存占用；其三，针对 MTP 三步草稿机制，用 CUDA 图融合第 2–3 步并实现 GPU 端原地元数据更新，消除 CPU 重建等待；其四，启用程序化依赖启动（PDL），在门控残差与 DeltaNet 链中重叠权重加载、归一化与路由计算，使多个核函数流水执行。最终在 B300 上达 514 tok/s（单请求），并在 GB200 上实现 RL rollout 与训练器的比特级一致（0/682536 位差异），吞吐保持 92.7%。

**「启示」** 当模型活跃参数规模下降至数十亿量级时，系统开销不再可忽略——真正的性能瓶颈从算力转向调度、内存布局与执行流编排；而端到端一致性（如 RLHF rollout）必须在不牺牲生产级优化（稀疏 KV、图融合、主机卸载）的前提下达成，这要求编译器级与算法级设计深度协同。

**「工程价值」** 该实践主要锻炼产品工程中的「可靠性」与「集成」能力：它验证了高阶推理特性（如 MTP、稀疏 KV、主机嵌入）与训练对齐（bitwise-identical RL）可在同一部署栈中共存。建议第二年学生尝试复现 DAPO-Math-17K 上的零错配对比实验，观察 BI 开关对 logprob bit 差异的影响。

**标签**: `#model-serving`, `#memory-optimization`, `#rlhf-integration`, `#hardware-aware-optimization`, `#moe-architecture`

---

## AI 产品与产业

<a id="item-tech-news-1"></a>
### [Gemini API 推出对话中系统指令与工具动态更新功能](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) ⭐️ 8.0/10

Gemini API 自 2026 年 12 月 3 日起在预览版中通过 Interactions API 支持对话中（mid-conversation）系统指令与工具的动态更新，仅限 gemini-4-neon 模型；开发者可在任意轮次插入 system\_input 步骤，携带新系统指令文本或 added\_tools/removed\_tools 工具变更，且不破坏此前对话的 prompt 缓存；该功能要求 top-level system\_instruction 和 tools 列表在各轮次中保持不变，以维持缓存有效性；当前不支持 MCP server 工具的更新。

rss · Google AI Blog · 12月3日 18:00

**「背景」** 此前 Gemini API 的系统指令和工具声明只能在会话初始化时设置，任何修改都会导致整个对话历史重处理，触发 prompt 缓存失效，带来额外延迟与 token 成本；开发者被迫采用将指令伪装为用户消息或反复重置系统配置等低效变通方案。

**「影响」** 使用 Interactions API 构建长周期 LLM 代理的开发者可显著降低多轮会话中的 token 开销与响应延迟，例如在检测到账户权限变更或生产冻结时，无需重传全部历史即可实时启用只读诊断策略并禁用部署工具。

**「社区讨论」** 无可用社区评论。

**「对产品工程的价值」** 该功能直接解决 LLM 代理在真实业务场景中动态适配权限、策略与能力的核心工程瓶颈，对正在设计状态感知型智能体（如运维助手、客服代理）的二年级本科生属于需立即掌握的 API 实践技能，当前处于可动手验证的预览阶段。

**标签**: `#LLM agents`, `#API design`, `#prompt caching`, `#system instructions`, `#tool integration`

---

<a id="item-tech-news-2"></a>
### [Hugging Face Transformers v5.26.0 发布：正式支持 Qwen4、Qwen4 MoE 等多模态模型](https://github.com/huggingface/transformers/releases/tag/v5.26.0) ⭐️ 7.0/10

Hugging Face Transformers 库于 2026 年 12 月 4 日发布 v5.26.0，正式集成 Qwen4（含 \`Qwen4ForCausalLM\` 和 \`Qwen4ForConditionalGeneration\`）与 Qwen4 MoE（含 \`Qwen4MoeForCausalLM\` 和 \`Qwen4MoeForConditionalGeneration\`）模型，支持文本、图像和视频生成；同时新增 Molmo3、WeatherNext 2 和 Liquid Codec 模型。Qwen4 基于 Gated DeltaNet、Qwen 稀疏注意力、GatedResidual 和 SwiGLU 架构，官方文档仅提供 \`Qwen/Qwen4-27B\` 检查点示例；Qwen4 MoE 文档未说明参数量、训练细节或具体能力。该版本还升级至 mamba-ssm v6 和 flash-attn4 v2，并修复了线性注意力、Flash Attention 兼容性及多个导出与推理 bug。

github · LysandreJik · 12月4日 02:09

**「背景」** Hugging Face Transformers 是一个广泛使用的开源库，用于加载、训练和部署各类预训练语言模型；此前版本（如 v5.25.0）已支持 Qwen3 系列模型及部分 MoE 架构，但未涵盖 Qwen4 及其 MoE 变体。Qwen4 是通义千问系列的最新迭代，引入了 Gated DeltaNet、Qwen Sparse Attention 和 GatedResidual 等新组件，而 Qwen4 MoE 则进一步扩展为稀疏激活的混合专家架构。

**「影响」** 产品团队现在可在生产环境中直接使用 Hugging Face Transformers 加载和运行 Qwen4 及其 MoE 变体，但需注意：Qwen4 MoE 的文档缺失关键规格（如参数量、专家数、硬件要求），且当前未提供官方基准测试或推理性能数据，导致工程选型时缺乏可验证的吞吐量、显存占用和延迟指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.marktechpost.com/2026/11/16/alibaba-qwen4-max-release/">Alibaba Releases Qwen 4 -Max: 2.4T MoE , 71B Active... - MarkTechPost</a></li>

</ul>
</details>

**标签**: `#multimodal`, `#LLM-architecture`, `#open-models`, `#transformers-library`, `#mixture-of-experts`

---

## AI × 法律 × 公共治理

<a id="item-law-governance-1"></a>
### [欧盟委员会就《数字服务法》实施效果启动法定证据征集](https://digital-strategy.ec.europa.eu/en/consultations/call-evidence-digital-services-act-evaluation) ⭐️ 7.0/10

欧盟委员会依据《数字服务法》（Digital Services Act, DSA）第 91 条的强制性义务，于 2026 年 12 月 4 日启动对 DSA 实施效果的正式评估，并公开征集利益相关方证据；该评估属于欧盟数字政府框架下的法定行政程序，非立法修订或执法决定，当前处于咨询阶段，最终综合报告须于 2027 年 11 月 17 日前提交欧洲议会、欧盟理事会和欧洲经济和社会委员会。DSA 是欧盟规制在线平台责任的核心法律，其适用对象包括所有向欧盟境内用户提供服务的中介服务提供者（如内容平台、应用商店、云服务等），特别针对超大型在线平台（VLOPs）和超大型在线搜索引擎（VLOSEs）设定了算法透明度、系统性风险评估、独立审计等 AI 安全治理要求。&\#x27;适用性&\#x27;（applicability）指法律条款开始产生约束力的时间点，DSA 自 2024 年 2 月起全面适用于所有中介服务提供者。

rss · EU Digital Strategy · 12月4日 08:13

**「路径层归属」** 同时构成‘数字政府’与‘AI 安全治理’双路径：前者因该行动是欧盟委员会依成文法（DSA 第 91 条）履行的法定行政评估程序，属典型数字时代公共部门政策反馈闭环；后者因 DSA 对 VLOPs/VLOSEs 的义务（如算法推荐透明度、风险建模、内容审核自动化系统的可解释性）直接嵌入 AI 系统生命周期监管。不构成‘知识产权’路径，因征集内容未涉及版权归属、训练数据授权或生成内容权属问题。

**「规则变动」** 本次行动并非新规则出台，而是执行 DSA 第 91 条明文规定的法定评估程序——欧盟委员会必须在 DSA 全面适用后约三年内（即 2027 年 11 月 17 日前）完成评估并提交报告。评估范围明确包括：DSA 目标实现程度、对中小企业（SMEs）的实际影响、监督架构（含欧洲数字服务委员会）运行效能、通知-行动机制等具体条款实施情况。该咨询本身不改变现行义务，但其收集的实证材料将直接影响后续监管解释、执法优先级设定或可能的立法修订建议。

**「实际影响」** 直接受影响群体包括：向欧盟提供中介服务的平台企业（尤其 VLOPs/VLOSEs 需准备算法文档与风险评估报告）、欧盟成员国数字监管机构（需配合评估并反馈执法经验）、以及参与咨询的中小企业与消费者组织（需在 2026 年 12 月至 2027 年 6 月间提交实证材料）。由于评估结果将支撑 2027 年 11 月后的监管决策，当前尚无法确定其是否会触发更严格的 AI 系统审计要求或调整中小企业豁免范围，存在政策不确定性。

**「学习路径」** 可进一步研读《数字服务法》第 91 条原文及配套《影响评估指南》（Commission Staff Working Document SWD\(2022\) 135 final），并对照欧盟委员会发布的《VLOP/VLOSE 系统性风险评估方法论说明》，理解算法透明度义务如何在数字政府行政程序中转化为可验证的技术文档要求。

**标签**: `#EU`, `#digital-government`, `#AI-safety-governance`, `#platform-regulation`, `#DSA`

---