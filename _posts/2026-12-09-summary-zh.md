---
layout: default
title: "Horizon Summary: 2026-12-09 (ZH)"
date: 2026-12-09
lang: zh
---

> 从 30 条内容中筛选出 10 条重要资讯。

---

**AI 与计算机基础**
1. [Python 运行时 AI 守卫实现](#item-ai-foundations-1) ⭐️ 8.0/10
2. [分离式预填充与解码](#item-ai-foundations-2) ⭐️ 7.0/10
3. [问题发现 vs. 问题求解](#item-ai-foundations-3) ⭐️ 6.0/10

**AI 研究前沿**
1. [SafeDTL：面向不可信用户的部署时学习安全机制](#item-ai-research-1) ⭐️ 9.0/10
2. [毒性评分的可复现性危机](#item-ai-research-2) ⭐️ 9.0/10

**AI 产品工程**
1. [用 gh secure 在两分钟内加固 GitHub 仓库](#item-tech-blog-1) ⭐️ 8.0/10
2. [dbshare.town：基于 AT 协议与 Bluesky 的 SQLite 数据库共享平台](#item-tech-blog-2) ⭐️ 8.0/10

**AI 产品与产业**
1. [vLLM v0.35.0 发布：支持 Kimi K3.1 Pro、Tencent HY4 等新模型，升级 CUDA 13.2/ROCm 10.1，启用 Blackwell/MI355X 专用解码](#item-tech-news-1) ⭐️ 8.0/10
2. [Google 在搜索中推出 Nano Banana 3 图像生成与编辑模型](#item-tech-news-2) ⭐️ 7.0/10

**AI × 法律 × 公共治理**
1. [欧盟委员会正式指定亚马逊 AWS 和微软 Azure 为《数字市场法》守门人](#item-law-governance-1) ⭐️ 9.0/10

---

## AI 与计算机基础

<a id="item-ai-foundations-1"></a>
### [Python 运行时 AI 守卫实现](https://machinelearningmastery.com/runtime-guardrails-for-ai-agents-monitoring-and-interrupting-agent-trajectories-in-python/) ⭐️ 8.0/10

该教程教读者用纯 Python 标准库实现一个运行时 AI 守卫（Watchdog），用于在 AI 智能体执行每一步工具调用前实时检查其安全性与合规性。它解决的是部署后才暴露的问题，如成本超支、无限循环、越权调用工具、参数中混入未授权的 PII（个人身份信息）或外部标识符（如邮箱、URL、订单号 A1001）、以及偏离原始任务目标等。守卫返回四种判决（Verdict）：允许（allow）、重写（rewrite）、暂停（pause）、终止（kill），并支持日志追踪（trace）和测试回放。所有代码基于 dataclass、正则表达式（re）、json 和 time 等标准库组件，不依赖 PyTorch、LLM 框架或第三方 AI 库。

rss · Machine Learning Mastery · 12月8日 11:00

**「可掌握的能力」** 读者能掌握面向对象设计中‘单一职责类’的实践——将多维度安全策略（预算、范围、循环、PII、参数来源校验）封装在一个可测试、可复用的 Watchdog 类中；同时提升对正则表达式（IDENTIFIER/PII 模式）、JSON 序列化、函数式控制流（如 approver 回调）和确定性测试（replay risky trajectories）的工程应用能力，这些均建立在大二已有的 Python 编程与基础软件工程认知之上。

**「前置知识」** 需熟练使用 Python 标准库中的 re（正则匹配）、json（序列化）、dataclass（数据结构建模）和基本 OOP（如类定义、实例方法）；理解函数作为参数传递（如 approver 回调）和异常处理机制。

**「动手练习」** 在本地新建 watchdog.py 和 monitor\_checks.py，完整复制文中 Step、TaskScope、Watchdog 类及 go\(\)测试函数；然后运行 python monitor\_checks.py，确认输出&\#x27;8/8 checks passed&\#x27;；接着故意注释掉\_watchdog.py 中第 67 行的 if step.tool not in s.allowed\_tools:判断，再次运行，观察第 3 项测试从 PASS 变为 FAIL，验证守卫逻辑的可测试性与可调试性。

**标签**: `#runtime monitoring`, `#AI safety`, `#Python implementation`

---

<a id="item-ai-foundations-2"></a>
### [分离式预填充与解码](https://machinelearningmastery.com/disaggregated-prefill-and-decode/) ⭐️ 7.0/10

该教程解释了大语言模型（LLM）推理中将预填充（prefill）和解码（decode）两个阶段拆分到不同计算节点执行的系统设计。预填充指一次性处理整个输入提示（prompt）并生成初始键值缓存（KV cache），而解码指逐个生成输出 token；二者在硬件资源需求（如显存带宽、计算吞吐）和延迟敏感性上差异显著，共用同一 GPU 易导致长预填充阻塞已启动的流式响应。分离后需通过网络传输 KV 缓存（例如使用 vLLM 的 NixlConnector），其开销（传输时间+队列延迟）必须小于所避免的相位干扰延迟，才能提升首字延迟（TTFT）或尾部逐 token 延迟。

rss · Machine Learning Mastery · 12月8日 17:07

**「学习价值」** 你能掌握 LLM 推理中‘预填充’（对完整 prompt 做一次前向传播并构建 KV 缓存）和‘解码’（基于已有 KV 缓存循环生成下一个 token）这两个关键阶段的区分及其系统级影响；并能用 Python 模拟双队列服务流程，通过修改带宽参数（如 4 GiB/s vs 100 GiB/s）观察 TTFT 如何随 KV 传输开销变化——这直接关联你已学的线性代数（KV 缓存维度计算）、Python 编程（heapq 模拟资源调度）和性能分析基础。

**「前置知识」** 需理解 LLM 自回归生成的基本流程（如 attention 机制中 KV 缓存的作用）、Python 中优先队列（heapq）的使用，以及基本的系统概念如带宽（GiB/s）、延迟（s）和队列阻塞。未掌握 KV 缓存原理或无 Python 模拟经验时，应先学习 Hugging Face Transformers 中 generate\(\)的 step-by-step 执行过程。

**「动手练习」** 运行文中的 Python 模拟代码，将 link\_gib\_per\_s 从 4 改为 2，重新执行并记录&\#x27;long&\#x27;请求的 ttft\_s 值；再手动计算其 KV 缓存大小 S\_KV（使用公式 2×32×8×128×4096×2 字节），验证该数值除以\(2×2^30\)是否近似等于代码输出的 transfer\_s。

**标签**: `#LLM inference`, `#system design`, `#latency optimization`, `#distributed serving`, `#undergraduate-applicable`

---

<a id="item-ai-foundations-3"></a>
### [问题发现 vs. 问题求解](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 6.0/10

本文指出，过去 50 年跨学科研究（如艺术教育、分子生物学、工业设计）一致表明：解决真实世界难题时，最困难的环节不是求解已有问题，而是‘问题发现’（problem finding）——即识别、界定、重构真正值得解决的问题。当前主流 AI 系统（如大语言模型）被设计为对已明确定义的问题（如‘解方程’‘分类图片’）快速输出答案，本质上是‘问题求解代理’（solving agent），而非支持人类探索模糊目标、迭代调整问题与方案的‘协作代理’（collaboration agent）。这导致 AI 可能高效地优化错误目标，忽视历史上催生突破性创新的探索性过程。

rss · fast.ai · 12月8日 13:00

**「学习价值」** 读者可建立‘问题发现’这一关键元认知能力的概念框架，理解其与传统 AI 任务（如监督学习、推理链）的本质区别；并能用该框架批判性分析课程中接触的模型（如 PyTorch 训练流程、Hugging Face pipeline）是否隐含‘预设问题边界’的假设，从而衔接已学的模型训练实践与更高阶的人机协同设计思维。

**「先修知识」** 需理解机器学习基本流程（数据→模型→预测）和常见任务类型（如分类、回归）；无需高级数学或系统设计背景。

**「实践练习」** 在 PyTorch 中复现一个标准图像分类训练循环（如 CIFAR-10 + ResNet18），然后手动修改其输入：将原始标签（如&\#x27;cat&\#x27;）替换为开放式提示（如&\#x27;这个图像里有什么值得关注的异常？&\#x27;），记录模型输出的不确定性（如 logits 熵值）和人工判断该提示是否构成有效‘问题发现’的依据。

**标签**: `#problem finding`, `#human-AI collaboration`, `#CS pedagogy`, `#interdisciplinary reasoning`, `#conceptual awareness`

---

## AI 研究前沿

<a id="item-ai-research-1"></a>
### [SafeDTL：面向不可信用户的部署时学习安全机制](https://arxiv.org/abs/2612.13633v1) ⭐️ 9.0/10

该研究针对部署时学习（DTL）中用户提供的类名与标签易受对抗攻击的问题，提出 SafeDTL 方法：要求新标签或同义词必须通过视觉证据（而非仅依赖 LLM/VLM 输出）验证。在四个基准上，SafeDTL 将对抗性类名混淆（misnaming）从 89.1%降至≤2.2%，将隐蔽的错误标签学习率从 95.0–100.0%降至≤26.2%，同时保持干净样本准确率变化在−1.1 至+2.0 个百分点范围内。

rss · arXiv CS.AI + CS.CL · 12月8日 18:23

**「初学者桥梁」** 当 AI 系统上线后，用户可能用新名字描述没见过的物体（如把‘松鼠’叫成‘毛绒跳鼠’），系统若盲目信任大语言模型（LLM）判断这是同义词，或仅靠多模态模型（VLM）确认图片“看起来合理”，就会被误导并错误归类。你需要理解监督学习中的标签定义、分类器决策边界，以及 LLM/VLM 的基本输入输出行为；一个可行的入门点是复现 SafeDTL 中“两张图在特征空间的余弦相似度是否超过阈值”这一视觉一致性检验模块。

**「方法」** SafeDTL 不直接采纳 LLM 生成的同义词建议或 VLM 对单张图像的命名置信度，而是引入三重视觉证据约束：（1）新标签加入已有类别前需 learner 显式同意；（2）LLM 提出的同义词仅为提案，仅当两组名称下采集的图像在视觉特征空间高度相似（如 ResNet-50 特征余弦相似度≥0.85）才被接受；（3）若某提案在多次验证中被视觉证据驳回，则自动移除。该设计在四个公开基准（含 ImageNet-1K、CUB-200 等）上经实证验证，报告了明确的攻击成功率下降数值和干净准确率波动范围。

**「相关性」** AI 本科生应关注 SafeDTL，因为它揭示了一个真实且可量化的部署风险：LLM/VLM 在开放词汇场景中作为“语义仲裁者”的脆弱性，且其防御方案不依赖模型重训练，仅通过视觉一致性校验与用户确认协议即可实现鲁棒性提升，这对设计可信边缘 AI 产品具有直接工程参考价值。

**「局限性」** 原文未声明方法在低分辨率图像、跨域分布偏移（如医疗影像）或实时性敏感场景下的有效性；实验中所有视觉特征提取均基于固定预训练模型（如 ResNet-50），未评估特征编码器本身被对抗扰动影响时的安全性。

**标签**: `#adversarial robustness`, `#deployment-time learning`, `#vision-language models`, `#label poisoning`, `#empirical security evaluation`

---

<a id="item-ai-research-2"></a>
### [毒性评分的可复现性危机](https://arxiv.org/abs/2612.13623v1) ⭐️ 9.0/10

该研究揭示了 AI 安全领域中广泛使用的自动毒性评分（如 Perspective API、LLM 裁判等）普遍存在不可识别、不可复现、不可验证的问题，核心原因在于缺乏工具版本、配置参数和构念定义的明确记录。作者通过三项实证研究验证：对 8215 篇论文的文献计量普查显示仅 11.3%的毒性评分可被识别；对 52 个数据集的纵向重评分发现 Perspective 德语分数自 2024 年起漂移达 0.32；对 177 位作者的调查显示仅 37%能复现自身结果。基于此，论文提出 ToxTrace 标准化报告框架，并公开 3.86 亿条按该框架归档的毒性评分。

rss · arXiv CS.AI + CS.CL · 12月8日 18:12

**「初学者桥梁」** 毒性评分不是文本固有的‘属性’，而是由特定工具（如 Perspective API）、特定版本/调用时间、特定配置（如阈值、语言模型权重）共同生成的临时计算结果；理解该问题需掌握‘可复现性’‘版本控制’和‘测量构念’（如‘攻击性’与‘侮辱性’是否被工具真正区分）等基础概念；一个现实入口是：在课程项目中使用 ToxTrace 模板记录自己调用 Hugging Face 分类器时的 model\_id、revision、tokenizer 配置和 prompt 模板。

**「方法」** 作者未提出新毒性检测模型，而是系统检验现有评估实践的基础设施可靠性：通过文献普查量化论文中工具标识与配置报告的缺失比例；通过在相同文本上跨时间调用 Perspective 等 API 进行重评分，实证测量漂移幅度；通过作者问卷验证实践认知与实际复现能力之间的差距；最终设计 ToxTrace——一种强制关联评分、工具标识、版本/时间戳、配置参数和目标构念的元数据模式，并将 3.86 亿条评分按此模式存档发布。所有结论均基于实测数据或调查响应，而非理论推演。

**「相关性」** AI 本科生应关注该工作，因为它明确揭示了一个关键能力边界：当前主流毒性指标不具备跨时间、跨工具、跨配置的可比性，任何声称‘模型 A 比模型 B 毒性低 15%’的结论，若未附带 ToxTrace 级元数据，即缺乏科学可验证性。

**「局限性」** 论文指出 ToxTrace 本身不解决底层模型的构念效度问题（例如，即使完整记录，Perspective 仍可能混淆‘粗俗’与‘歧视’），且其归档数据依赖原始 API 在关停前的可用性。

**标签**: `#reproducibility`, `#evaluation validity`, `#toxicity measurement`, `#infrastructure dependency`, `#open science`

---

## AI 产品工程

<a id="item-tech-blog-1"></a>
### [用 gh secure 在两分钟内加固 GitHub 仓库](https://blog.github.com/security/secure-your-repository-in-two-minutes-gh-secure/) ⭐️ 8.0/10

rss · GitHub AI and ML · 12月8日 20:06

**「背景」** 开源维护者常因安全配置入口分散、操作繁琐而忽略基础防护；现实中，PHP 代码注入、Uber 凭据泄露、Equifax 未更新漏洞等事件均源于缺失五类可一键启用的设置。

**「方案」** gh secure 是 GitHub 安全实验室开发的免费 CLI 扩展，通过单条命令（如 gh secure --yes）为公共仓库批量启用五项核心安全机制：分支保护（强制 PR 审查，避免直推恶意提交）、私有漏洞报告通道（提供结构化保密表单，替代公开 Issue 或邮件）、密钥扫描与推送保护（实时拦截含 API 密钥等敏感凭据的提交，并扫描历史）、Dependabot 告警与安全更新（识别已知依赖漏洞并自动提 PR，但不自动合并或部署）、CodeQL 代码扫描（检测 SQL 注入、危险 Actions 工作流等可建模缺陷，告警默认不阻断合并）。它仅修改仓库设置，不触碰源码；支持 --dry-run 预览所有变更，并在检测到已有规则集时主动提示而非覆盖。

**「启示」** 这五项设置并非抽象最佳实践，而是针对真实攻击链（推送恶意代码、凭据泄露、未修复依赖、隐蔽漏洞）设计的可审计、可逆、低侵入性防线——它们共同构成开源项目可立即启动且持续有效的安全基线。

**「价值路径」** 该工具主要锻炼集成能力：将分散的安全能力封装为统一、可脚本化的配置接口。建议你克隆 gh-secure 源码，阅读其 ruleset 应用逻辑，理解它如何协调 GitHub REST API 与现有规则共存。

**标签**: `#security-configuration`, `#operational-tradeoffs`, `#open-source-maintenance`, `#developer-tooling`, `#incident-learning`

---

<a id="item-tech-blog-2"></a>
### [dbshare.town：基于 AT 协议与 Bluesky 的 SQLite 数据库共享平台](https://simonwillison.net/2026/Dec/9/dbshare-town/) ⭐️ 8.0/10

rss · Simon Willison · 12月9日 04:01

**「背景」** 传统文件共享服务需自行托管数据，面临内容审核、法律追责与运维成本等现实约束；而 AT 协议的 PDS（个人数据服务器）机制支持任意类型文件存储，且天然具备内容寻址、CORS 开放与权限细分能力，为轻量级、用户自主的数据发布提供了新路径。

**「方案」** dbshare.town 不托管任何数据库文件，而是通过 AT 协议授权获取用户 PDS 的细粒度访问权限：使用 repo:town.dbshare.database 写入公开数据库记录，blob:application/x-sqlite3 上传 SQLite 文件至 PDS blob 存储，并利用新推出的 Spaces 机制（space:town.dbshare.vault）实现私有数据库隔离；所有文件直传 PDS（如调用 com.atproto.repo.uploadBlob），URL 含稳定 DID 与 CID 哈希，配合 PDS 默认开放的 CORS 头，使 Datasette Lite 等客户端可直接读取并渲染数据库，彻底剥离服务方的内容托管责任。

**「启示」** dbshare.town 表明，将应用逻辑与数据托管解耦、依托协议层原生能力（如内容寻址、CORS、scoped 权限）构建用户主权的数据工具，可在不牺牲可用性前提下显著降低产品合规与运维复杂度。

**「价值路径」** 该实践主要锻炼产品工程中的「集成」能力——即识别并桥接底层协议（AT Protocol）的未被主流使用的基础设施能力（如 blob 上传、Spaces 隐私控制）以支撑新型数据工作流；下一步可尝试复现一次端到端上传+Datasette Lite 加载流程，验证 PDS 响应与 CORS 行为。

**标签**: `#AT-Protocol`, `#SQLite`, `#decentralized-storage`, `#CORS`, `#product-architecture`

---

## AI 产品与产业

<a id="item-tech-news-1"></a>
### [vLLM v0.35.0 发布：支持 Kimi K3.1 Pro、Tencent HY4 等新模型，升级 CUDA 13.2/ROCm 10.1，启用 Blackwell/MI355X 专用解码](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM 项目于 2026 年 12 月 8 日正式发布 v0.35.0 版本，全面支持 Kimi K3.1 Pro（NVIDIA Blackwell 与 AMD MI355X）、Tencent HY4/HY4 Flash（含 multimodal 和 DFly speculative decoding）、Thinking Machines Inkling 2 系列（1M 上下文）、NVIDIA Nemotron Shortcut/Diffusion、Liquid AI LFM3-Omni 等 15+ 新模型；默认 Python 升级至 3.14、CUDA 升级至 13.2.1、ROCm 升级至 10.1，并为 Blackwell（GB300）和 MI355X 提供 CuTe DSL 专用解码、FP8 QSA、DSpine 推理等已实测性能提升的后端能力；移除了 Mamba1、DBRX、TeleChat2/3 等旧模型及 \`lm-format-enforcer\` 结构化输出后端。

github · khluu · 12月8日 11:07

**「背景」** vLLM 是一个开源高性能大语言模型推理引擎，以 PagedAttention 内存管理与 CUDA/ROCm 高度优化内核著称；此前 v0.34.x 已初步支持部分 Blackwell 特性与 ROCm 9.x，但缺乏端到端模型适配与硬件专属加速路径。

**「影响」** 使用 A100/H100 的开发者可立即部署 DeepSeek-V4.1（SM80/SM90），而部署 Kimi K3.1 Pro 或 HY4 Flash 的团队必须升级至 v0.35.0 才能获得 Blackwell/MI355X 上的完整 TP8 KV 缓存、DSpine 推理与 DCP 优化，否则将无法启动或严重降速。

**「社区讨论」** 无可用社区评论。

**「工程路线价值」** 该版本对生产环境 LLM 服务选型具有直接决策影响：若团队计划在 Blackwell 或 MI355X 上部署 Kimi、HY4 或 Inkling 2 等新模型，则需立即升级 vLLM 至 0.35.0 并验证 CuTe DSL 内核与 DSpine 配置；若仅使用旧模型（如 LLaMA-2/3）且未依赖已弃用功能，则可暂缓升级。

**标签**: `#inference-optimization`, `#model-support`, `#hardware-enablement`, `#multimodal-llm`, `#speculative-decoding`

---

<a id="item-tech-news-2"></a>
### [Google 在搜索中推出 Nano Banana 3 图像生成与编辑模型](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/) ⭐️ 7.0/10

自 2026 年 12 月 8 日起，Google 将其最新图像生成模型 Nano Banana 3 全球部署至 Google Search，用户可直接在搜索框中通过自然语言提示创建图像，或通过搜索框内的加号（+）菜单、AI 模式或 Google Lens 的“创建”选项上传并编辑图像。该模型支持透明背景输出，并在指令遵循精度、角色一致性及现实世界知识理解方面有明确提升，但未公开架构细节、延迟数据或外部 API 接入方式。

rss · Google AI Blog · 12月8日 17:00

**「背景」** Nano Banana 3 是 Google 继 Nano Banana 1 和 2 之后推出的第三代轻量级图像生成与编辑模型，此前版本已集成于 Google Lens 和部分 AI Mode 场景中；本次升级首次将完整能力（包括透明背景输出、分层编辑、多轮一致性保持）直接嵌入 Google Search 主界面，无需跳转至专用应用或 API 环境。

**「影响」** 非专业设计用户现在可在不离开 Google Search 的前提下完成轻量级视觉原型迭代（例如房间改造草图或概念可视化），但所有生成与编辑操作均严格限定于 Google Search 界面内，无法导出为可编程调用的 API 服务或集成至第三方工作流。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3">Announcing Nano Banana 3 | Google Cloud Blog</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/">Nano Banana 3 brings precise creative control to your images</a></li>

</ul>
</details>

**标签**: `#image-generation`, `#search-integration`, `#ai-workflow`, `#product-launch`, `#transparency-support`

---

## AI × 法律 × 公共治理

<a id="item-law-governance-1"></a>
### [欧盟委员会正式指定亚马逊 AWS 和微软 Azure 为《数字市场法》守门人](https://digital-strategy.ec.europa.eu/en/news/commission-designates-amazons-and-microsofts-cloud-services-under-digital-markets-act) ⭐️ 9.0/10

2026 年 12 月 8 日，欧盟委员会依据《数字市场法》（Regulation \(EU\) 2022/1925）正式指定亚马逊云服务（AWS）和微软 Azure 为其“守门人”（gatekeeper），适用对象为二者在欧盟境内的云平台服务。该决定是已完成的行政认定行为，非草案或建议，具有法律约束力，并设定了六个月的强制合规期限（即截至 2027 年 6 月 8 日）。‘守门人’是 DMA 创设的法定概念，指在核心平台服务中具有持久市场支配地位、对内部市场具有重大影响、且其平台已成为企业与终端用户之间不可或缺通道的大型数字平台；此处的‘核心平台服务’明确包含云服务（cloud computing services），而 AI 服务被认定为强化其守门人地位的关键技术要素。

rss · EU Digital Strategy · 12月8日 08:16

**「路径层归属」** 属于‘数字政府’与‘AI 安全治理’的实质性交叉，但主导层为‘数字政府’。理由是：该指定直接约束公共部门采购与公共服务交付所依赖的底层云基础设施（如欧盟成员国政府上云、电子政务系统部署），行使的是数字公共基础设施监管技能；同时因 AI 服务被明确认定为强化守门人地位的结构性要素，故亦触发 AI 安全治理中对关键 AI 支撑设施的可控性、互操作性与防锁定（lock-in）要求。

**「规则变动」** 《数字市场法》第 3 条授权欧盟委员会对满足三项定量与定性标准（规模门槛、市场影响力、守门人地位稳固性）的平台服务作出正式守门人指定。本次决定援引该条款，将 AWS 和 Azure 的云服务列为守门人，从而自动触发 DMA 附件 A 所列全部适用义务，包括但不限于：保障数据可携性、禁止自我优待、开放互操作接口、允许第三方应用公平接入等。该指定是终局性行政决定，非征求意见稿或初步意见——此前 2026 年 6 月 25 日发布的‘初步观点’已于今日正式确认。

**「实际影响」** 欧盟成员国政府 IT 采购部门及使用 AWS/Azure 部署公共服务的承包商，将面临六个月内必须适配新互操作标准与数据迁移机制的技术调整压力；同时，依赖单一云平台开发 AI 应用的中小企业可能获得更强议价能力与迁移工具支持。但具体义务清单是否扩展至生成式 AI 模型托管、推理 API 调用等新兴场景，尚无官方说明，存在解释不确定性。

**「学习路径」** 可进一步研读《数字市场法》附件 A（Annex A）中关于‘云计算服务’（cloud computing services）的具体义务条目，并对照欧盟委员会 2023 年发布的《守门人指定指南》（Guidelines on the application of the DMA’s gatekeeper designation criteria）理解‘AI 集成如何强化守门人地位’的评估逻辑。

**标签**: `#EU`, `#Digital Markets Act`, `#cloud computing`, `#AI infrastructure`, `#gatekeeper regulation`

---