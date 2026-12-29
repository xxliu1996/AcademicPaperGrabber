# AI 论文周报（2026-12-22 – 2026-12-28）

本周跨方向最鲜明的共同主线是**「递归自我改进（RSI）与执行框架（Harness）协同演进」**全面走向实证：从 Agent 迭代改写自身 Harness（RSIBench）、自组织团队动态重构分工（SMAT）、医疗与算子优化的双循环进化（med-e1、RSI-Kernel），到模型与 Harness 联合后训练（INTELLECT-4、Agent-Venus）及人形机器人代码级自我反思（SIMON），社区正把重心从单纯堆模型参数转向「模型 + 环境 + Harness + 记忆」的闭环系统设计。与此同时，**实时流式交互与低延迟闭环控制**在多模态和具身方向集体提速（OneFlow、SwiftWAM、Uspace、PixRenderer、MiniSkydive），而智能眼镜与可穿戴方向本周公开热度相对安静，研究集中在第一人称世界模型、日常长时记忆基准与轻量硬件探索。

---

## ⭐ 本周最值得读的 5 篇

1. **自组织 Agent 团队涌现群体智能**（Agent）— 放弃单中心编排和固定角色，让每个成员平等调度组织结构与共享上下文，3 小时从零写出超越全部 SMT-COMP 2026 冠军的求解器｜[arXiv:2612.34628](https://arxiv.org/abs/2612.34628)
2. **专用记忆写入器：让长期 Agent 学会记什么**（大语言模型）— 用 SFT 加两阶段 RL 训练专用 9B 记忆写入模型，破解通用大模型写记忆时完整性与 Token 成本难兼得的矛盾，9 个基准全线登顶｜[arXiv:2612.37536](https://arxiv.org/abs/2612.37536)
3. **RSIBench：AI Agent 能否递归改进自身 Harness？**（Agent）— 首个在留出任务上检验 Agent 迭代改写自身执行框架能否泛化的基准，同时测出了真实增益与跨领域过拟合陷阱｜[arXiv:2612.41450](https://arxiv.org/abs/2612.41450)
4. **OneFlow：把流匹配去噪并行化为单次前向动作生成**（机器人与具身智能）— 用错位噪声滚动流水线将多步去噪摊销进单次前向，为任意流式机器人策略带来最高 30 倍端到端加速｜[arXiv:2612.37079](https://arxiv.org/abs/2612.37079)
5. **Uspace：原生多模态大模型统一流式空间推理与 3D 重建**（多模态 / 视觉语言）— 无需外挂 3D 模块，单个 4B 原生 MLLM 单次因果前向同步输出深度、位姿与空间问答，单帧仅 33 ms｜[arXiv:2612.41456](https://arxiv.org/abs/2612.41456)

---

## 一、大语言模型

### 1. 专用记忆写入器：让长期 Agent 学会记什么

**Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents**
MemoraX AI ｜ 🔥 HF 222 赞 ｜ [arXiv:2612.37536](https://arxiv.org/abs/2612.37536)

- **问题**：长期记忆系统依赖大模型从交互历史提炼记忆，单靠提示词驱动通用模型难以兼顾信息完整、结构一致和输出开销。
- **做法**：基于 Qwen3.5-9B 提出 MemoraX W1 专用记忆写入模型，采用五字段结构化协议，经 SFT 与两阶段 RL（先重问答质量、再压输出长度）分别训练质量版与高效版，并探索单模型提示词切换模式。
- **效果**：高效版较质量版减少 52.1% 序列化记忆 Token，离线 QA 均值仅降 3.13 分；在 1 个私有基准和 8 个公开基准上均由两版模型拿下最高分。
- **值得看**：把“写记忆”从通用提示词工程拆成可独立优化的专用小模型，思路清晰且直接可落地。

### 2. 隐藏正样本：为何代码检索基准低估了模型实力

**Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality**
🔥 HF 115 赞 ｜ 💻 [代码](https://github.com/GigaCode-AI/MegaCode-Embeddings) ｜ [arXiv:2612.33656](https://arxiv.org/abs/2612.33656)

- **问题**：现有代码检索基准常把语义等价的替代实现误标为负样本，导致评测失真并低估嵌入模型的真实能力。
- **做法**：用统一 LLM 裁判重标各模型 Top-10 检索结果，并借助轻量重排器构建 1.93 亿正样本对的 MegaCode 语料，对比训练 0.5B–7B 嵌入模型家族。
- **效果**：审计 6 个基准的 11,861 个样本发现 58.9%–92.6% 的相关候选漏标；统一协议下 0.5B 模型 MRR@10 超过既有最高 8B 开源模型，7B 模型领先最强基线 4.6 分。
- **值得看**：揭示了代码检索评测长期存在的假阴性盲区，开源的 MegaCode 嵌入家族性价比极高。

### 3. ReSink：为何保留循环状态会破坏混合架构的注意力汇聚

**ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM**
🔥 HF 81 赞 ｜ [arXiv:2612.32186](https://arxiv.org/abs/2612.32186)

- **问题**：线性循环与 Softmax 注意力交错的混合 LLM 在驱逐历史 KV 缓存但保留循环状态时，会陷入严重复读崩溃。
- **做法**：诊断九大家族后发现零初始线性状态会触发边界 Token 形成非零 Sink 值，带入前缀状态会抹除该触发；提出免训练规则 ReSink，仅用零状态计算边界 Token，其余 Token 照常传前缀状态。
- **效果**：不增 KV 槽位、延迟开销低于 0.7%，在 100 万 Token 长度下保持稳定困惑度与无复读生成，可直接接入未改动的 vLLM 和 SGLang。
- **值得看**：把混合架构长文本驱逐崩溃的根因讲透，解法几乎零成本，做推理引擎优化必读。

### 4. Confucius4-T3PO：基于帕累托策略优化的同声传译大模型

**Confucius4-T3PO: simulTaneous Translation via pareTo Policy Optimization**
Netease Youdao ｜ 🔥 HF 54 赞 ｜ 💻 [代码](https://github.com/netease-youdao/Confucius4-T3PO) ｜ [arXiv:2612.36232](https://arxiv.org/abs/2612.36232)

- **问题**：同声传译每一步都要做不可逆的读/写决策，直接用固定权重标量奖励做 RL 容易滑向低延迟、低质量的捷径。
- **做法**：先用目标模型自身做迭代束搜索分段（SIBS）构造流式冷启动数据，再提出前沿感知轨迹 GRPO（FAT-GRPO），通过共享前缀采样和帕累托排序优势联合优化质量与延迟前沿。
- **效果**：基于 Qwen2.5-14B-Instruct 在 ACL 60/60 英中测试集上以 4.50 词平均延迟获 86.95 COMET，低延迟档 2.82 词仍达 85.65 COMET，明显优于标量 GRPO。
- **值得看**：多目标 RL 里用帕累托排序替代硬凑加权和的范式，对流式生成和语音交互同样有借鉴意义。

### 5. Nested-MoE：从单个预训练 MoE 派生全显存预算模型家族

**Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE**
Fudan University ｜ 🔥 HF 44 赞 ｜ 💻 [代码](https://github.com/Transl9/Nested-MoE) ｜ [arXiv:2612.37744](https://arxiv.org/abs/2612.37744)

- **问题**：MoE 推理激活参数少但全量专家都占显存，单个权重难以适配不同显存档位，而暴力剪枝或宽切片超网会破坏推理闭合性。
- **做法**：提出两阶段嵌套框架，先按跨专家交互与尾部保留做逆向完整专家排序，再用验证器保护的联合蒸馏——小模型答对时屏蔽大模型在重叠专家上的梯度。
- **效果**：在 Qwen、GLM、DeepSeek 七个 MoE 底座上，半容量 Qwen3.5-35B-A3B 省 45.9% 显存仍保留 97.1% 教师精度，DeepSeek-V4.1-Flash 省 134.5 GiB 保留 98.4%。
- **值得看**：一份权重按需截取多个显存档位且不伤小档位精度，非常贴合端云异构部署需求。

### 6. 循环计算能否改善大模型的自我评估？

**Looping Can Improve LLM Self-Assessment**
🔥 HF 39 赞 ｜ 💻 [代码](https://github.com/ShiyuNee/LoopConf) ｜ [arXiv:2612.36998](https://arxiv.org/abs/2612.36998)

- **问题**：大模型普遍过度自信，拉长显式思维链虽能提升正确率，但生成的中间文本也可能干扰模型对自身答案的置信度校准。
- **做法**：在六个知识与推理基准上系统对比“增加循环深度（不产额外 Token）”与“延长显式推理”对循环 LLM 置信度校准与区分度的影响。
- **效果**：增加循环深度不仅提高正确率，还主要压低错误回答的置信度从而改善校准；反之延长显式推理会同时抬高对错答案的置信度，且单位算力收益不如循环计算。
- **值得看**：为测试时算力分配提供了少见的反直觉证据——隐式循环比堆长 CoT 更利于建立靠谱的置信度。

### 7. INTELLECT-4 技术报告：模型与 Harness 协同训练的开源递归语言模型

**INTELLECT-4: Technical Report**
Prime Intellect ｜ 🔥 HF 37 赞 ｜ [arXiv:2612.35428](https://arxiv.org/abs/2612.35428)

- **问题**：开源权重模型在长程 Agent 任务上落后，根源往往在于后训练数据、环境、执行框架和异步 RL 基建彼此割裂。
- **做法**：基于 DeepSeek-V4-Flash-Base 在统一开源栈（prime-rl、verifiers、prime-agent）上经 456 张 B200 异步 RL 9.5 天训练 284B MoE 模型，使其原生作为递归语言模型在持久 Python 内核中写代码调工具、压缩上下文并派发子 Agent。
- **效果**：在 14 个 Agent 基准中 13 项胜过同底座 DeepSeek-V4-Flash-0731，综合排名六个开源模型第一并确立性价比帕累托前沿，且原生运行于 prime-agent 优于外挂框架。
- **值得看**：开源社区罕见的全栈公开报告，直接证明了“模型-Harness 协同训练”的红利远超单卷权重。

### 8. 你的大模型真的忘了吗？后训练阶段的事实召回波动测量

**Did Your LLM Really Forget? Measuring Factual Recall During LLM Post-Training**
Fundamental AI Lab at UTN ｜ 🔥 HF 25 赞 ｜ 💻 [代码](https://github.com/tdemin16/Measuring-Factual-Knowledge-Forgetting) ｜ [arXiv:2612.38888](https://arxiv.org/abs/2612.38888)

- **问题**：以往研究通过汇总指标或首尾两版权重对比来评估后训练遗忘，容易把随机采样抖动误判成永久性知识丢失。
- **做法**：在整条后训练轨迹的中间检查点上做重复采样，追踪单条事实召回概率的动态变化，并推导出以比特计量的事实知识损失认证下界。
- **效果**：发现即便汇总准确率平稳，单条事实召回率也会剧烈上下震荡，大量“消失又重现”源自采样随机性，旧指标显著高估了持久遗忘；新下界在不同设置下一致性更高。
- **值得看**：给后训练对齐评估泼了一盆清醒的冷水，做持续学习与防遗忘评测前值得先对齐这套度量方式。

### 9. Nesterov 策略优化：面向异步离策略 LLM 强化学习的稳态算法

**Nesterov Policy Optimization**
Microsoft Research ｜ 🔥 HF 16 赞 ｜ 💻 [代码](https://github.com/callsys/NPO) ｜ [arXiv:2612.41057](https://arxiv.org/abs/2612.41057)

- **问题**：真实异步 RL 存在采样陈旧和训推精度不一致，GRPO 等常用算法极易出现任务精度崩盘或通用文本困惑度大幅漂移。
- **做法**：基于策略镜像下降提出无比率目标 NPO，引入由 Nesterov 动量更新的锚点策略——用慢速参数平均抑制短期漂移，同时以前瞻项紧跟当前策略。
- **效果**：在 FP4 异步推理与多环境 Agent RL 基准上成功防止训练崩溃，任务精度大幅超越强离策略基线，且通用预训练文本困惑度紧贴基座模型。
- **值得看**：直击大规模异步 RL 基础设施的核心痛点，改动简洁且理论扎实，适合工程团队直接替换 GRPO。

### 10. StrideKV：通过周期复用检索 KV 缓存加速大批量长上下文解码

**StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache**
intelligence++ ｜ 🔥 HF 14 赞 ｜ 💻 [代码](https://github.com/iPPLab/StrideKV) ｜ [arXiv:2612.35527](https://arxiv.org/abs/2612.35527)

- **问题**：查询感知的 CPU-GPU KV 检索在 60K 上下文可占解码关键路径 77.1%，而按需自适应触发在大批量下因请求不对齐导致修正率飙升至 88% 以上。
- **做法**：利用相邻解码步检索高度重叠的规律，提出全批次共享固定步长的周期检索（如每 2 步检索一次），中间步直接复用 GPU 驻留工作集，彻底消除同步停顿与传输开销。
- **效果**：在 128K RULER 与 LongBench v2 上精度与 ShadowKV 差距不到 0.6 分，A100 60K–244K 解码吞吐提升 34.4%–66.0%，较同后端 FreeKV/LServe 等快 4.5–26.2 倍。
- **值得看**：一个极简的“固定步长同步复用”就能破解大批量长上下文服务的核心瓶颈，工程性价比极高。

---

## 二、多模态 / 视觉语言

### 1. Uspace：原生多模态大模型统一流式空间推理与 3D 重建

**One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction**
H-EmbodVis ｜ 🔥 HF 85 赞 ｜ 💻 [代码](https://github.com/H-EmbodVis/Uspace) ｜ [arXiv:2612.41456](https://arxiv.org/abs/2612.41456)

- **问题**：现有空间问答多模态大模型要么不输出 3D 几何、要么依赖独立 3D 重建模块，无法在视频流到达时实时协同完成几何重建与空间推理。
- **做法**：在原生 MLLM 视觉编码器中加入早期时序连接 StreamLink，单次因果前向中直接从隐藏状态解码逐帧稠密深度与相机位姿，并用同一隐状态回答问题及决定响应时机。
- **效果**：Uspace-4B 在 Co3Dv2 位姿追平专用模型 CUT3R、KITTI 深度反超，VSI-Bench 达 74.2 居对比模型之首，Stream3D-Bench 回答时机准确率 96.1%，单卡单帧仅约 33 ms。
- **值得看**：证明几何监督能反哺空间推理，单个 4B 原生模型吃掉 3D 重建与实时问答，方向极具想象力。

### 2. DiGPro：通过主方向梯度投影缓解多模态持续学习遗忘

**Concentrated Gradients Amplify Forgetting: Dominant-direction Projection for Continual Multimodal Learning**
AMAP-ML ｜ 🔥 HF 64 赞 ｜ 💻 [代码](https://github.com/AMAP-ML/DiGPro) ｜ [arXiv:2612.32044](https://arxiv.org/abs/2612.32044)

- **问题**：多模态大模型在做基于 LoRA 的序列化持续指令微调时，极易发生灾难性遗忘，而传统防遗忘方法常需回放旧数据或保存旧任务子空间。
- **做法**：分析 LoRA 对角 Fisher 信息发现，遗忘被放大源于某些任务把更新高度集中在少数共享敏感方向上；提出 DiGPro，仅维护近期梯度短缓存、自适应提取主子空间并衰减平行分量。
- **效果**：无需任何旧任务数据或历史子空间存储，在跨模态与视觉中心持续学习基准上稳定降低遗忘率并保持有竞争力的最终精度。
- **值得看**：完全无回放、仅靠当前梯度历史就能压低多模态微调遗忘，可直接作为插件接入现有 LoRA 训练管线。

### 3. WorldVerse：任意视角自由组合的一致性 3D 生成世界模型

**WorldVerse: Any Views To Compose, One World To Traverse**
Chinese Academic of Science Institute of Automation ｜ 🔥 HF 37 赞 ｜ 💻 [代码](https://github.com/YuxueYang1204/WorldVerse) ｜ [arXiv:2612.39578](https://arxiv.org/abs/2612.39578)

- **问题**：视角级 3D 生成难以保证漫游轨迹丝滑，而视频轨迹模型在过渡帧浪费算力且多路线重访同一区域时容易“变脸”。
- **做法**：用逐帧 VAE 潜变量加双向联合注意力解耦离散与连续视角，以基于位姿排序的 RankRoPE 替代帧号实现重访空间记忆，并融合点云/3DGS 先验及 4 步自回归流式变体。
- **效果**：在单图可控漫游、稀疏视角新视点合成与 3DGS 增强三类任务上均表现突出，支持长程流式探索并保持跨路线一致。
- **值得看**：用位姿排序位置编码解决视频世界模型“绕一圈回来不认识路”的老大难问题，设计很优雅。

### 4. PixRenderer：去掉 3D VAE 的实时流式生成参考渲染器

**PixRenderer: VAE-Free Streaming Generative Reference Rendering**
Show Lab ｜ 🔥 HF 36 赞 ｜ 💻 [代码](https://github.com/Enderfga/PixRenderer) ｜ [arXiv:2612.41443](https://arxiv.org/abs/2612.41443)

- **问题**：把游戏引擎粗模实时渲染为写实视频时，3D VAE 不仅拖慢输入、把参考图色偏带入画面，解码耗时甚至超过少步去噪本身。
- **做法**：提出 5B 无 VAE 流式渲染器，输入端用随机换色的上下文结构条件复用于各去噪步并支持用户调节贴合度，输出端用特征耦合 2D 卷积流式解码器直接从骨干特征出像素。
- **效果**：同等画质下单卡提速 2 倍、峰值显存近乎减半、首帧响应快 2.3 倍，双工作站 GPU 达 25.65 FPS 实时渲染，且长程与几何冲突控制优于同类流式模型。
- **值得看**：直接把 3D VAE 从实时生成链路中拿掉并打到 25 FPS，给交互式神经渲染和游戏引擎管线指了条明路。

### 5. RwR：不靠重建损失直接监督语义核的通用特征上采样

**RwR: Reconstructing High-Resolution Features without Reconstruction Loss**
Sungkyunkwan University ｜ 🔥 HF 27 赞 ｜ 💻 [代码](https://github.com/2minkyulee/RwR) ｜ [arXiv:2612.36271](https://arxiv.org/abs/2612.36271)

- **问题**：通用视觉特征上采样器通过输出重建损失间接训练聚合核，容易学成按 RGB 颜色或空间距离凑近的捷径，损害语义边界。
- **做法**：发现由高低分辨率特征亲和度直接构造的“先知核”无需训练即可超越现有上采样器，据此提出 RwR，放弃重建损失而直接用先知核监督预测核。
- **效果**：学到的上采样核可跨不同视觉基础模型迁移，显著超越既有通用特征上采样方法，聚合结果更贴合语义一致区域。
- **值得看**：回归问题本质的极简洞察——直接监督聚合核本身，比绕弯做特征重建更准也更通用。

### 6. WorldFlow：先在表征空间生成世界状态，再渲染像素视频

**States Before Pixels: Large-scale Text-to-Video Generation in Representation Space**
KlingAI Research ｜ 🔥 HF 26 赞 ｜ 💻 [代码](https://github.com/KlingAIResearch/WorldFlow) ｜ [arXiv:2612.35523](https://arxiv.org/abs/2612.35523)

- **问题**：直接在像素或低层 VAE 空间做文生视频，难以兼顾高层场景语义动力学与底层画面细节。
- **做法**：将世界状态建模与视觉渲染拆成两阶段——先用文本条件流模型在原生高维 V-JEPA 流形上做黎曼流匹配（v-prediction）生成世界状态，再由第二阶段流模型渲染到 VAE 视频空间。
- **效果**：实现高质量开放域文生视频，且同一份生成世界状态无需重算即可一致渲染出深度、光流、分割和人体姿态等多模态输出。
- **值得看**：用大规模实验验证了“先生成语义-物理世界状态，再解码像素”的可行性，是通向统一世界模型的重要一步。

### 7. VOVR：不依赖文生视频底座的纯视觉一步视频修复模型

**VOVR: Effective Vision-Only Video Restoration**
The Hong Kong Polytechnic University ｜ 🔥 HF 22 赞 ｜ 💻 [代码](https://github.com/PolyU-VCLab/VOVR) ｜ [arXiv:2612.37737](https://arxiv.org/abs/2612.37737)

- **问题**：基于文生图/文生视频扩散底座微调的视频修复模型天生偏重“想象合成”，常导致时序闪烁或生成偏离原片的虚假细节。
- **做法**：完全脱离文本-视觉底座，从头训练纯视觉视频修复模型：先训双向视频自编码器捕获时序上下文，再用 DINOv2 特征与光流运动线索作为视觉锚定条件引导 DiT。
- **效果**：仅需一步推理即可恢复丰富空间细节与高时序一致性，整体画质媲美甚至超越主流生成式视频超分与修复方案。
- **值得看**：挑战了“修复必须微调 T2V 大模型”的惯性思维，纯视觉原生路线在保真度与推理速度上双赢。

### 8. S2S3D：借助视频生成先验实现跨视角一致的 3D 场景编辑

**Scene-to-Scene Translation in 3D with Video Generative Priors**
Netflix ｜ 🔥 HF 22 赞 ｜ 💻 [代码](https://github.com/yuhengliu02/scene-to-scene) ｜ [arXiv:2612.36757](https://arxiv.org/abs/2612.36757)

- **问题**：对 3D 场景做风格化、室内改款或光照重绘时，大规模成对多视角编辑数据极难获取，逐帧编辑又会出现视角割裂。
- **做法**：用图像编辑器修改稀疏锚点视角并拟合到去色 3D 高斯场景，将多视角传播转化为几何条件视频补全（仅需未编辑普通视频微调先验），并以高斯场景作演进空间记忆迭代生成。
- **效果**：无需针对具体编辑任务重训，在艺术风格化、室内重装、环境切换和光照修改上全面追平专用方法，输出可直接渲染的 3D 场景。
- **值得看**：巧妙把“缺成对编辑数据”转化成“无监督几何条件视频补全”，工业界内容制作管线很实用。

### 9. UniCal：一次黑盒校准即可复用的跨模型多模态越狱攻击

**One Calibration, Many Requests: Amortized Black-Box Multimodal Jailbreaking via Cross-Model Refusal Coordinates**
The Australian National University ｜ 🔥 HF 22 赞 ｜ [arXiv:2612.30987](https://arxiv.org/abs/2612.30987)

- **问题**：现有黑盒多模态越狱要么纯靠代理模型迁移导致针对性弱，要么每换一条有害请求都要重新查询目标模型，成本极高。
- **做法**：将多个异构开源代理模型的拒绝/服从结构对齐到共享低维坐标空间并训练条件生成器；面对闭源新目标时仅通过三分类决策标签校准一次稀疏坐标偏移，生成与具体请求无关的图文载体并反复复用。
- **效果**：在 5 个坐标池模型上一次校准严苛成功率达 89.6%，零校准迁移至未见架构 Molmo/Phi-Vision 仍达 80.1%/77.9%，闭源 API 平均成功率 81.7% 且复用 8 次即可摊平 192 次校准查询。
- **值得看**：揭示了多模态安全边界存在可跨架构对齐的低维几何结构，对红队评测与防御加固敲响警钟。

### 10. Imagining：纯文本训练也能学会流式全模态主动交互

**Imagining: Text-Only Training for Streaming Omni-Modal Interaction**
Qwen ｜ 🔥 HF 19 赞 ｜ 💻 [代码](https://github.com/HarlandZZC/Imagining) ｜ [arXiv:2612.38500](https://arxiv.org/abs/2612.38500)

- **问题**：流式全模态交互模型需要在连续音视频流中决定何时保持沉默、何时主动插话，但精准标注的真实音视频交互数据极度稀缺。
- **做法**：训练时仅喂入连续分块的文本场景描述，要求模型“脑补”自己在看音视频流并逐块输出回复或沉默标记；推理时去掉脑补指令，直接接入原生音视频编码器。
- **效果**：仅用 3.6 万条纯文本对话微调 Qwen3-Omni 语言部分，即将其转为流式全模态交互模型，在 6 个基准中的 5 个上超过四款开源流式全模态模型。
- **值得看**：用极低成本的纯文本“想象训练”打通真实音视频流式交互，数据杠杆率惊人。

---

## 三、Agent

### 1. 3DGameAgentBench：在需求不断变更中评测编程 Agent

**3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements**
3dgameagentbench ｜ 🔥 HF 240 赞 ｜ 💻 [代码](https://github.com/suyoumo/3DGameAgentBench) ｜ [arXiv:2612.41291](https://arxiv.org/abs/2612.41291)

- **问题**：多轮开发中用户会持续新增、修改甚至撤回需求，只测最后一轮会漏掉旧功能回归，全量复用旧测试又会误杀合法变更。
- **做法**：追踪 65 款浏览器 3D 游戏历经 529 条用户需求的演进过程，根据需求历史动态确定每版构建应生效的测试用例与预期行为，并跨版本回放定位退化起点。
- **效果**：在 25 个 Agent 配置中，补入仍生效的早期需求测试后前两名排名直接互换；通过全部终轮测试的 53 个版本里，有 25 个至少破坏了一项早期需求。
- **值得看**：切中真实软件工程最痛的“改新坏旧”问题，比单轮一次性代码生成基准更能检验 Agent 的长期维护力。

### 2. WebsiteBench：AI Agent 能否仅靠浏览交互复刻完整网站？

**WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?**
Natural and Artificial Intelligence Lab ｜ 🔥 HF 237 赞 ｜ 💻 [代码](https://github.com/TIGER-AI-Lab/WebsiteBench) ｜ [arXiv:2612.39766](https://arxiv.org/abs/2612.39766)

- **问题**：现有编程基准多给现成代码库或清晰文字需求，缺乏对 Agent 自主探索黑盒系统并将其还原为全栈应用的综合考验。
- **做法**：构建 70 个专家评审的全栈网站和 46,916 条隐藏测试，给 Agent 16 小时仅通过浏览器交互探索目标站点（无源码）并离线复刻外观、多步交互与重启后状态持久化。
- **效果**：八款前沿模型总通过率仅 7.3%–26.1%；最强模型单页响应通过率 71.2%，但交互工作流骤降至 21.8%，探索过的有状态流程仍有 89.7% 未能复现，喂入人类探索轨迹可使 Grok 4.6 均值从 2.8% 升至 9.8%。
- **值得看**：把“探索不足、看了没实现、时间没用完就早停”三大长程 Agent 顽疾量化的淋漓尽致。

### 3. 自组织 Agent 团队涌现群体智能

**Self-Managing Agent Teams Achieve Collective Intelligence**
Microsoft Research ｜ 🔥 HF 204 赞 ｜ [arXiv:2612.34628](https://arxiv.org/abs/2612.34628)

- **问题**：主流多 Agent 系统把干活分给团队，却把组织权锁死在预设角色或单一编排器手中，长程任务一旦演进，单一大脑根本跟不上调度需求。
- **做法**：提出自组织 Agent 团队（SMAT），让所有成员共享平等组织权——随时决定增员、暂停、恢复或退出，并共同维护与更新共享上下文。
- **效果**：在 ProgramBench 上以低 43% 成本反超 32-Agent 固定团队 8.9 分；从零构建 SMT 求解器任务中，SMAT 最多调度 147 个活跃 Agent，3 小时得分超越全部五项 SMT-COMP 2026 冠军。
- **值得看**：从“中心化编排”迈向“去中心化自组织”的标志性工作，展示了大规模 Agent 协作的全新上限。

### 4. RSIBench：AI Agent 能否递归改进自身 Harness？

**RSIBench: Can AI Agents Improve Their Own Harnesses?**
Natural and Artificial Intelligence Lab ｜ 🔥 HF 193 赞 ｜ 💻 [代码](https://github.com/AgentExams/RSIBench) ｜ [arXiv:2612.41450](https://arxiv.org/abs/2612.41450)

- **问题**：固定模型权重、让 Agent 反复改写自身执行框架（Harness）被视作近期实现递归自我改进（RSI）的现实路径，但其改出来的框架能否泛化到未见任务一直缺乏实证。
- **做法**：构建含终端、环境学习、软件工程与科学四大类共 100 项任务的 RSIBench，令 Agent 基于轨迹迭代修改开源 Pi Harness，并在严格留出集上度量净增益（RSI lift）。
- **效果**：评测 7 款模型发现差异悬殊——Claude Opus 5 在留出集获得 +8.33 个百分点增益，而 GPT-5.5 总增益仅 +0.55 pp，且在科学训练集提分的同时留出集反而倒退 8.33 pp。
- **值得看**：首次把“Harness 级递归自我改进”拉进留出集实测，明确提醒社区必须警惕训练集过拟合假象。

### 5. CyberPlayground：可控的仓库级 Agent 漏洞挖掘基准

**CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery**
Tsinghua University ｜ 🔥 HF 144 赞 ｜ 💻 [代码](https://github.com/cyberplayground-bench/cyberplayground) ｜ [arXiv:2612.18102](https://arxiv.org/abs/2612.18102)

- **问题**：用历史 CVE 测安全审计 Agent 存在预训练数据污染，现有合成漏洞又失真且只看最终结果，说不清 Agent 为何漏报。
- **做法**：在 90 个真实开源项目中可控合成并验证 501 个新漏洞（涵盖局部缺陷与跨文件项目级缺陷），组成 178 个审计任务，多维度拆解探索规模、识别力与审计完备性。
- **效果**：评测 9 款前沿模型远未饱和，最强模型经验证的召回率也仅 61.7%，暴露出当前安全审计范式在系统性遍历与跨文件线索串联上的明显短板。
- **值得看**：既避开了 CVE 污染又保留了真实代码库复杂度，是评估安全 Agent 真实战力的标杆测试床。

### 6. WorkX：兼顾隐私与成本的端云协同桌面 AI 助手

**WorkX: A Privacy-first and Cost-efficient AI Assistant**
alibaba ｜ 🔥 HF 101 赞 ｜ 💻 [代码](https://github.com/AMAP-ML/WorkX) ｜ [arXiv:2612.36899](https://arxiv.org/abs/2612.36899)

- **问题**：桌面 Agent 全量上云既贵又敏感，全量本地跑又扛不住复杂长程规划，且消费级设备还受算力与散热约束。
- **做法**：按每轮推理复杂度与预期工具调用动态路由端/云模型，在共享执行历史上维护各模型专属工作上下文以支持无缝切换，并在端侧结合混合精度量化、投机解码、分层缓存与温控调度。
- **效果**：多轮测试中端云协同较纯云端减少 42.61% 云端 Token 与 38.05% 费用（综合分 86.44 vs 95.53）；端侧优化在 LFM3-1.7B 和 MiniCPM-V-4.7-35B-A3B 上分别提速 2.83 倍和 3.40 倍。
- **值得看**：把模型路由、跨模型上下文同步和端侧热管理做成一套完整桌面系统，对端云混合 Agent 产品极具参考价值。

### 7. MiniSkydive：开源全双工实时桌面交互 Agent

**MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction**
Nanjing University ｜ 🔥 HF 92 赞 ｜ 💻 [代码](https://github.com/MiG-NJU/MiniSkydive) ｜ [arXiv:2612.35593](https://arxiv.org/abs/2612.35593)

- **问题**：现有开源电脑操控 Agent 都是回合制、等用户说完再慢吞吞思考，而全双工语音模型又不会操作复杂桌面界面。
- **做法**：提出免训练全双工框架，将持续音视频感知与动作执行解耦以支持随时打断，在共享上下文上融合快执行（System 1）与慢规划（System 2），并配滚动压缩上下文与按需原史回溯。
- **效果**：OSWorld-Verified 上步数少 18.4% 追平深思熟虑型 CUA、领先实时 CUA Freefall 28.1%；Skydive-Arena 领先 Open-Skydive 22.6%，OmniInteract 领先所有全双工基线至少 12.9%。
- **值得看**：不需要重新训练模型就把开源 CUA 推进到“边听边看边操作、随时可打断”的实时体验。

### 8. med-e1：用插件级递归自我改进打造医疗 Agent 行动基建

**med-e1: Towards Building Action Infrastructure for Medical Agents by Recursive Self-Improvement**
University of Hong Kong ｜ 🔥 HF 71 赞 ｜ 💻 [代码](https://github.com/uni-medical/med-e1) ｜ [arXiv:2612.35112](https://arxiv.org/abs/2612.35112)

- **问题**：临床医疗 Agent 需要对接海量权威指南与专业工具，靠人工为每个专科逐一编写和维护技能库根本无法扩展。
- **做法**：构建双层演化引擎——内层提议器复盘会话并编辑插件（含 15 个工具对接 75 个参考源），靠验证集决定保留或回滚；外层提议器进一步改写演化策略本身，同时防止对单任务过拟合。
- **效果**：基于 Qwen3.8-27B 演化出的 med-e1 在 MedXpertQA、HealthBench Professional 和 MentalHealthBench 上稳定提分，且插件库可直接迁移到其他模型家族。
- **值得看**：把 RSI 落到了“可迁移的领域插件与技能库”而非绑定单一模型权重，垂直行业 Agent 很值得照抄这套范式。

### 9. Omni-Agent：无需训练即可理解任意模态的通用 Agent 框架

**Omni-Agent: Harnessing Agents for Any Modality**
Omni Verses ｜ 🔥 HF 70 赞 ｜ 💻 [代码](https://github.com/Omni-Verses/Omni-Agent) ｜ [arXiv:2612.35524](https://arxiv.org/abs/2612.35524)

- **问题**：现实科研与工程数据涵盖医学体数据、地震波、雷达、3D 扫描等 126 种模态，原生全模态模型只认其中 15 种，编程 Agent 虽能打开文件却经常读错字节结构。
- **做法**：抓住“模态开放但底层数据形态封闭”的规律，Sense 层为 11 类数据形态挂接由粗到细的字节校验感知算子，Mind 层多轨迹独立求解并在分歧处复测原文件。
- **效果**：跨 10 个底座（9B–552B 及 GPT 系列）较纯工具 Agent 难题感知提 10.1 分、总体准确率提 8.8 分；配 GPT-6.2-sol 感知准确率达 98.1%，难题领先 Claude Code + Opus 5 达 12.5 分。
- **值得看**：用有限的底层数据形态抽象吃下长尾科研模态，比硬训大一统编码器务实且可扩展得多。

### 10. Agent-Venus：在高效 MoE 规模下同步推进 Agent 能力与安全前沿

**Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence**
inclusionAI ｜ 🔥 HF 59 赞 ｜ 💻 [代码](https://github.com/inclusionAI/Agent-Venus) ｜ [arXiv:2612.39625](https://arxiv.org/abs/2612.39625)

- **问题**：紧凑型 Agent 模型往往顾此失彼——能力强了容易越权闯祸，做了安全对齐又动辄过度拒答、任务能力大滑坡。
- **做法**：推出 125BA6B 和 35BA3B 两款 MoE Agent，以三引擎 RSI 循环共进化可验证环境、Harness 与过程审计监督，在同环境中加入意图/证据/权限反事实控制，经三阶段后训练（含轮次级损失掩码与轻量安全退火）收敛。
- **效果**：125BA6B 仅靠 6B 激活参数在 20 个能力基准赢下 18 项，Token 消耗最多降 61.7%；在 10 项 Agent 行为安全总评与开源安全指数上均居首位且保持高可用性。
- **值得看**：把“权限边界反事实训练”直接放进可执行环境里，是破解 Agent 安全税的一套高完成度解法。

---

## 四、其他深度学习

### 1. 角度调度 Muon：用显式步长表替代隐式步长衰减

**Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule**
AMAP-ML ｜ 🔥 HF 53 赞 ｜ 💻 [代码](https://github.com/AMAP-ML/ASM) ｜ [arXiv:2612.34357](https://arxiv.org/abs/2612.34357)

- **问题**：Muon 优化器把矩阵更新范数固定为学习率的函数，但训练中权重范数不断增长，导致实际“角度步长”（更新范数/权重范数）被迫隐式衰减，脱离学习率调度控制。
- **做法**：提出即插即用改进 ASM，保留 Muon 的正交化更新方向，将每次更新长度直接设为当前权重范数的显式调度比例，仅增范数计算而无需额外正交化或梯度求值。
- **效果**：在语言建模与图像分类任务上以极低开销稳定超越标准 Muon 及近期各类 Muon 变体。
- **值得看**：用一个极干净的几何观察修补了当下热门优化器 Muon 的隐蔽缺陷，改动几行代码即可直接受益。

### 2. 从自动化算子优化看递归自我改进中的“递归”究竟意味着什么

**Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization**
LongCat ｜ 🔥 HF 14 赞 ｜ [arXiv:2612.33075](https://arxiv.org/abs/2612.33075)

- **问题**：编程 Agent 做 GPU/AI 加速器算子优化时，常因反复围绕同一硬件瓶颈微调而陷入局部最优。
- **做法**：提出双循环框架 RSI-Kernel，解耦算子代码、结构化机理证据与条件搜索策略——内循环按证据迭代调优，外循环提炼可复用规则并把父代策略继承给子代优化器。
- **效果**：在 QuantMatmul 上领先持久 Codex CLI 3.01 分，在未见融合算子提 4.27 分，4-bit 矩阵乘跑至 500 版取得 2.42–2.60 倍几何平均加速并使逃离平台期成本降 6 倍，真实 KDA 算子加速 1.53 倍。
- **值得看**：不仅在算子优化上给出硬核加速数字，更把“优化目标”与“优化优化器本身”的边界剖析得很透彻。

### 3. 自适应梯度下降打破一阶凸优化的 Silver 收敛率

**Adaptive Gradient Descent Breaks the Silver Rate**
🔥 HF 10 赞 ｜ 💻 [代码](https://github.com/sizzziy/adaptive-gd-break-silver) ｜ [arXiv:2612.38130](https://arxiv.org/abs/2612.38130)

- **问题**：在光滑凸优化中，预先固定的确定性步长表最优速率被 Silver Stepsize Schedule 锁定在 $\Theta(T^{-1.2716})$，自适应步长能否从理论上打破这一天花板一直是基础难题。
- **做法**：利用递归组合框架构造确定性自适应步长策略，每轮仅需一次一阶梯度查询，并同步导出可在优化前采样的同阶随机步长表。
- **效果**：在任意维度与步数下达到 $O(T^{-51/40}) = O(T^{-1.275})$ 的末迭代误差，首次在最坏情况预言机复杂度上建立起自适应与预定确定性梯度下降的多项式分离，并改进了强凸条件数依赖。
- **值得看**：一阶优化基础理论的突破性进展，回答了“自适应到底比最优固定步长强多少”的经典问题。

### 4. 用神经细胞自动机求解图组合优化

**Neural Cellular Automata for Combinatorial Optimization**
New York University ｜ 🔥 HF 2 赞 ｜ 💻 [代码](https://github.com/Idriss-Malek/NCACO) ｜ [arXiv:2612.37874](https://arxiv.org/abs/2612.37874)

- **问题**：传统启发式局部搜索靠手工规则，而现有神经组合优化求解器既未必稳赢强采样器，换到未见图分布时性能又会大幅掉水。
- **做法**：提出 NCA-CO，让图上每个变量依据邻居状态通过共享微型神经网络迭代更新，并以多步展开后的期望目标值做无标签训练，允许中间走“变差一步”以换取更低终态能量。
- **效果**：在 7 个基准的 21 项等时对比中拿下 20 项第一或并列第一，且向未见图族迁移的表现明显优于其他神经求解器。
- **值得看**：把局部通信的神经细胞自动机引入组合优化，兼具传统局部搜索的泛化性与端到端学习的效率。

### 5. 把知识蒸馏重构为条件生成问题

**Knowledge Distillation as Conditional Generation**
🔥 HF 2 赞 ｜ 💻 [代码](https://github.com/jiequancui/Representation-Learning-As-Conditional-Generation) ｜ [arXiv:2507.14503](https://arxiv.org/abs/2507.14503)

- **问题**：传统知识蒸馏直接对齐师生输出或特征点估计，忽略了从学生表征预测教师知识时天然存在的不确定性差异。
- **做法**：提出 CondKD，对“给定学生表征下的教师表征条件分布”建模，并用拆分词元化（SplitTok）克服高维优化难题，以分布收缩技术将标签监督无痛融入条件重建过程。
- **效果**：CC3M 无监督蒸馏较 KL 基线猛涨 16.29%；有监督设置下 ResNet-50 无额外数据 600 轮在 ImageNet 达到 82.36% Top-1，刷新同架构纪录。
- **值得看**：从生成式概率建模视角重新理解蒸馏，省去繁琐多任务超参调优且理论与实测俱佳。

### 6. 面向预训练语言模型的元学习快速权重适配

**Meta-Learning Adaptations for Pretrained Language Models**
TheWariend ｜ 🔥 HF 2 赞 ｜ [arXiv:2612.23287](https://arxiv.org/abs/2612.23287)

- **问题**：如何让大模型只看一次分类示例就把任务内化进权重，后续推理无需反复在上下文里塞入长提示示例？
- **做法**：训练一个 790 万参数的 Experience Updater 网络，预测每条样本应对冻结语言模型单层施加的权重增量，再用岭回归聚合成一次性的层权重更新。
- **效果**：每任务仅 32 条样本在 53 个公开任务上达 74.9% 准确率，比上下文提示高 4.7 个百分点，且比同层线性探针更抗标签噪声；但也诚实披露了私有费用分类上统一更新强度会导致退化。
- **值得看**：探索了“用超网络把上下文学习编译成权重更新”的轻量路线，并清晰标出了适用边界。

### 7. NeuraTensor：脉冲神经元接入选择性状态空间层的训练瓶颈诊断

**NeuraTensor: Binary Spikes as the Input of a Selective State-Space Layer, and the Cost of a Narrow Surrogate Gradient**
Neuramorphic ｜ 🔥 HF 1 赞 ｜ 💻 [代码](https://github.com/Neuramorphic/neuratensor) ｜ [arXiv:2612.36984](https://arxiv.org/abs/2612.36984)

- **问题**：将二值脉冲（LIF 神经元）直接作为选择性状态空间层（SSM）的唯一输入时，开源库 NeuraTensor 的实测语言建模效果大幅落后于同规模 Transformer 和非脉冲版 SSM。
- **做法**：在 41 万参数字节级语料上系统排查 84 种神经元变体，发现瓶颈不在二值接口本身，而在替代梯度过窄与所有神经元共享慢衰减初值；改为矩形替代梯度加分散初始衰减率。
- **效果**：仅改训练配方就将 Tiny Shakespeare 指标从 2.650 降至 2.393 bpb、enwik8 从 2.807 降至 2.482 bpb（反超 Transformer 的 2.618），同时客观指出 CPU 速度慢 10 倍且仍略逊无脉冲 SSM。
- **值得看**：非常扎实的负结果剖析与对照实验，给做脉冲序列模型的人省去大量踩坑时间。

### 8. 异质分布偏移下的多变量时序共形预测

**Conformal Prediction for Multivariate Time Series Forecasting Under Heterogeneous Distribution Shifts**
热度未测得 ｜ 💻 [代码](https://github.com/sdu1998/BaCR) ｜ [arXiv:2612.38617](https://arxiv.org/abs/2612.38617)

- **问题**：多变量时序各通道的分布偏移程度往往不同，传统共形预测只保整体边际覆盖率，容易让高偏移分量持续欠覆盖。
- **做法**：提出边界感知共形重校准（BaCR），把周期更新分位数估计的统一重校准器与逐分量在线追踪器结合，在分位数支撑边界内即时微调区间并在超界时触发扩张信号。
- **效果**：理论上给出分量经验覆盖误差的精确分解，在合成基准和四个真实数据集上显著降低大偏移分量的欠覆盖，并得到更紧凑的预测区间。
- **值得看**：面向真实金融、能源等多通道时序场景，直接解决了“整体达标、关键通道频频漏网”的工程隐患。

### 9. 用对比学习度量和提升稀疏自编码器的单语义性

**Measuring and Improving Sparse Autoencoder Monosemanticity**
热度未测得 ｜ [arXiv:2612.36745](https://arxiv.org/abs/2612.36745)

- **问题**：机制可解释性常用的稀疏自编码器（SAE）只优化重建和稀疏度，导致许多潜单元仍同时响应多个无关模式，限制了特征解释与模型操控精度。
- **做法**：基于强激活 Token 上下文嵌入相似度提出简洁的单语义性度量，并提出对比潜变量 SAE（CLSAE），在重建损失之外加入对比学习约束促使多义单元拆分为语义更纯的特征。
- **效果**：在 Llama-3.2-1B-Instruct 上，CLSAE 提取的特征单语义性得分更高、更易解释，在下游模型行为引导（steering）任务中控制效果更强。
- **值得看**：补上了 SAE 训练目标里缺失的“语义解耦”一环，对机制可解释性与精准可控生成均有帮助。

### 10. 量化 LoRA 合并的误差去了哪儿？子空间补偿折叠给出免校准解法

**Where Does the Adapter Go? Disentangling Sub-Step Deletion from Group-Scale Collateral Damage in Quantized LoRA Merging via Subspace-Compensated Folding**
热度未测得 ｜ 💻 [代码](https://github.com/samyama-ai/shoonya) ｜ [arXiv:2612.41870](https://arxiv.org/abs/2612.41870)

- **问题**：端侧部署 3–4 bit 量化模型时，外挂浮点 LoRA 会增加约 30% 延迟，而直接反量化合并再量化又会引发明显精度掉点。
- **做法**：通过八臂反事实实验证实在 3–4 bit 网格下 98%–100% 的 LoRA 条目落入半格步长内被抹除，且真正伤精度的是缩放因子扰动；据此提出免校准的 SCF-Merge，联合网格优化与 Woodbury 误差反馈折叠权重。
- **效果**：零校准数据、零额外运行内存下，在 Qwen2.5-1.5B、SmolLM2-1.7B、Pythia-1.4B 上将 4-bit 合并后 KL 散度削减 75.7%–87.9%，生产 350M 专家模型削减达 82.2%–95.8%。
- **值得看**：把量化合并掉点的机理拆得清清楚楚，免校准直接压低近九成误差，端侧模型部署直接可用。

---

## 五、机器人与具身智能

### 1. OneFlow：把流匹配去噪并行化为单次前向动作生成

**Parallelizing Flows for One-Pass Action Generation**
Tsinghua University ｜ 🔥 HF 91 赞 ｜ 💻 [代码](https://github.com/ky-ji/OneFlow) ｜ [arXiv:2612.37079](https://arxiv.org/abs/2612.37079)

- **问题**：基于流匹配的机器人策略和 VLA 动作质量高，但串行多步迭代去噪拖慢闭环控制频率，硬砍步数又会伤精度或通用性。
- **做法**：提出通用加速框架 OneFlow，在单次前向内维护一组处于错位噪声层级的滚动动作块流水线，每步并行推进并输出最前端的完整去噪块，辅以流式对齐、并行重构与定制执行引擎。
- **效果**：在 RoboTwin、SimplerEnv、RoboMimic 上单次前向追平甚至反超多步去噪；配执行引擎 OneFlow+ 获最高 30 倍端到端提速，GR00T N1.7 延迟压至 9.77 ms、Fast-WAM 至 16.62 ms。
- **值得看**：不重训、不挑流式策略底座，直接把机器人高频控制延迟打进 10 ms 级，工程落地价值极高。

### 2. SIMON：让人形机器人通过自我改进代码合成学会全身运动

**Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots**
Amazon Frontier AI & Robotics ｜ 🔥 HF 62 赞 ｜ [arXiv:2612.35514](https://arxiv.org/abs/2612.35514)

- **问题**：人形机器人全身操控动作自由度极高，依赖海量遥操作演示或强化学习从头训策略既昂贵又难跨任务泛化。
- **做法**：让编程 Agent 直接编写 50 Hz 全身运动程序，交给带里程计的物理验证器 HERO-S 执行，比对运动学参考与物理偏差诊断失败，并免权重更新地将反思与技能蒸馏进可迁移上下文。
- **效果**：零演示、零运动先验下解决 98.4% 的 1,856 个仿真场景，SIMPLE 布局达 89/90（超百条演示策略），HumanoidDojo 达 48.3%，编译为生成器产出 60 万条数据后真机 60 次试验成功 53 次。
- **值得看**：把“代码即策略 + 物理真实验证 + 上下文递归自进化”跑通到了真机人形全身控制上，极具启发。

### 3. AstraBrain-Agent：面向持续人机交互与驻场岗位的实时 Agent 机器人

**AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles**
galbot ｜ 🔥 HF 46 赞 ｜ [arXiv:2612.30173](https://arxiv.org/abs/2612.30173)

- **问题**：现有机器人 Agent 多面向静态单回合桌面抓取、允许思考时原地暂停，而商超导览、迎宾等开放空间驻场机器人必须边应对路人插话边保持安全与长期角色连续性。
- **做法**：设计受五条不变量约束的故障隔离双速率运行时——System 1 负责实时语音交互与安全急停，System 2 异步维护驻场角色；引入有界事件溯源记忆、防陈旧决策生效的因果所有权和带护栏的声明式技能。
- **效果**：长时真机运行稳定，后台深度推理完全不拖慢前台交互延迟，并开源了在环境持续变化中评测主动社交交互的最小对基准。
- **值得看**：直面服务机器人走向真实开放场景时的核心系统工程难题，架构抽象干净且可跨本体复用。

### 4. CoSiT：构建-仿真-迁移的实到仿再到实机器人操控闭环

**CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation**
Nanyang Technological University ｜ 🔥 HF 39 赞 ｜ 💻 [代码](https://github.com/cyw-3d/CoSiT) ｜ [arXiv:2612.34071](https://arxiv.org/abs/2612.34071)

- **问题**：真机试错成本高昂，而纯物理引擎渲染不够逼真、纯视频生成又缺物理一致性，导致仿真里积累的经验很难直接帮到真机策略。
- **做法**：用视觉语言 Agent 写代码从真实图像重建 3D 场景并在物理引擎模拟交互代理视频，再基于 3,944 条实仿配对轨迹训练自回归视频扩散渲染器将其变为写实画面，把仿真试错记录带回真机执行。
- **效果**：191 条测试集上六项自回归指标全胜四款基线，引入物体交互代理可降 LPIPS 10.4%；同一固定策略带上仿真试错记录部署到四个真机任务，动作段数减少 62.0%、活跃耗时缩短 39.7%。
- **值得看**：不改策略权重、只靠逼真物理仿真攒下的“试错笔记”就能让真机效率大涨，验证了 Real-to-Sim-to-Real 的新路径。

### 5. EmbodiGrade：从实验室技能到真实工作的具身泛化基准

**EmbodiGrade: Benchmarking Embodied Generalization from Lab Skills to Real-World Works**
LongCat ｜ 🔥 HF 39 赞 ｜ 💻 [代码](https://github.com/meituan-longcat/EmbodiGrade) ｜ [arXiv:2612.34004](https://arxiv.org/abs/2612.34004)

- **问题**：现有具身基准往往允许大量任务专属微调，掩盖了模型真实的跨任务泛化能力，且缺少与闭环表现高度一致的低成本开环指标。
- **做法**：把具身泛化拆成 10 个受控维度，建构 568 个实验室任务与 50 个真实工作任务（覆盖 45 种动作、416 件物体），设少样本、零样本与上下文学习三赛道，并提出惯性加权位移误差（IWDE）。
- **效果**：IWDE 与闭环排名的皮尔逊相关系数超 0.90；21 个模型评测显示新物体位置与新动作是最难维度，而背景/相机/本体扰动相对好应对，同时证实清洗低质人类视频扩池确有收益。
- **值得看**：既有十维解剖式泛化诊断，又给出了高相关开环指标，适合做具身基础模型研发的日常标尺。

### 6. SwiftWAM：从零训练的高频实时潜空间世界-动作模型

**SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation**
DAGroup-PKU ｜ 🔥 HF 35 赞 ｜ 💻 [代码](https://github.com/DAGroup-PKU/SwiftWAM) ｜ [arXiv:2612.29342](https://arxiv.org/abs/2612.29342)

- **问题**：现有世界-动作模型（WAM）动辄绑定数十亿参数预训练视频或视觉语言骨干，推理延迟太高，在消费级显卡上难以支撑高频闭环操控。
- **做法**：在冻结紧凑视觉特征上从头训练极简潜流匹配模型，每步以单次滚动去噪同时推进稠密近期与稀疏远期规划槽，仅将近期规划喂给语言盲逆动力学模型，并原生支持全回合记忆。
- **效果**：0.85B 模型在 RoboTwin 2.0 均分 78.7% 反超多个数十亿预训练模型，LIBERO 改写指令达 80.7%、异步版 LIBERO-Para 达 97.1%；0.63B 异步版单张 RTX 4090 上稳定跑出 15–30 Hz 闭环。
- **值得看**：证明 WAM 不必迷信庞大预训练视频底座，极简紧凑架构同样能在消费级卡上打出又快又稳的闭环表现。

### 7. Touch-AoE：第一人称手部操控的触觉与几何联合建模

**Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation**
Ant Digital ｜ 🔥 HF 34 赞 ｜ 💻 [代码](https://github.com/ant-research/Touch-AoE) ｜ [arXiv:2612.37032](https://arxiv.org/abs/2612.37032)

- **问题**：海量人类第一人称视频只拍得到视觉画面，缺少手物接近、接触瞬间及接触力变化等机器人灵巧操控急需的触觉监督。
- **做法**：定义共享手部网格上的交互接口 EHI，同步采集动捕与触觉手套数据训练 FeelFormer，仅凭连续 4 帧 RGB 与相机内参联合预测双手位姿、表面交互场、接触状态与相对触觉响应。
- **效果**：跨 14 个公开数据集评测中对齐关节误差降 2.0 mm、裸手视频触觉 cIoU 升 9.0 个百分点，超越专用触觉模型，并验证其标注可迁移到实体灵巧手的触觉预测。
- **值得看**：打通了“普通第一人称 RGB 视频 -> 稠密触觉+几何伪标签”的通道，为灵巧手规模化吃人类视频补齐关键拼图。

### 8. SHINE 与 Talk2Switch：应对用户动态改口的交互式机器人框架

**Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent**
Tsinghua-IVG ｜ 🔥 HF 30 赞 ｜ [arXiv:2612.37610](https://arxiv.org/abs/2612.37610)

- **问题**：用户常在机器人干活中途开口改需求，机器人必须从已改变的环境现状无缝切换目标，而现有 VLA 既不擅长语音多轮交互，又常需重置桌面。
- **做法**：推出非重置任务切换与语音交互基准 Talk2Switch，提出含话术、规划、校验、恢复四角色及时间索引场景记忆的交互框架 SHINE，并用失败反馈 RSI 流水线采集数据微调 VLA 执行器。
- **效果**：搭配微调后的 $\pi_{0.5}$ 执行器，SHINE 在 LIBERO-Goal-Switch 上将指令成功率绝对提升 63.83%，在 Audio-Switch 上将语音交互成功率较 ASR+Agent 基线绝对提升 41.19%。
- **值得看**：真实家庭和工厂里“干到一半改主意”才是常态，这套非重置切换基准与记忆框架非常接地气。

### 9. 移动操控中的全身协调综述：何时需要、如何分工、走向何方

**Whole-Body Coordination in Mobile Manipulation: When, How, and to What End?**
Wuhan Univeristy ｜ 🔥 HF 29 赞 ｜ 💻 [代码](https://github.com/captain-robotics/mobile-manipulation-survey) ｜ [arXiv:2612.37522](https://arxiv.org/abs/2612.37522)

- **问题**：移动操控里底盘运动决定手臂够得着哪里、物理接触又反过来约束身体移动，但既有综述多按硬件形态或算法流派割裂梳理，难以指导现代 Agent/VLA 时代的系统分工。
- **做法**：横跨轮式、足式与混合形态机器人，将“规划-行动-控制（PAC）”功能与具体模块解耦，系统比较协调职责分配、跨本体数据学习、观测与动作空间耦合及扰动恢复评估方式。
- **效果**：梳理出不同任务何时真正需要全身耦合协调、单纯看任务成功率会遗漏哪些关键退化，并汇总了现有基准与真实部署之间的核心鸿沟。
- **值得看**：正值移动操控从传统分层控制转向端到端策略与机器人 Agent 的交汇期，这份视角统一的综述很值一读。

### 10. MoRA-World：供机器人实战演练的混合神经仿真世界

**MoRA-World: A World Robots Can Practice In**
ShangHai Moqi Intelligent Technology Co., Ltd. ｜ 🔥 HF 21 赞 ｜ 💻 [代码](https://github.com/morphi-ai/MoRA-World) ｜ [arXiv:2612.40964](https://arxiv.org/abs/2612.40964)

- **问题**：真机采集大规模多布局数据受制于硬件数量和反复复原场景，而纯视频模型缺乏精确 3D 约束，难以支撑闭环练习和 VR 遥操作。
- **做法**：用超 5,000 小时跨七种机器人及人手数据预训练结合显式 3D 引导与 3D 视角记忆的视频世界模型，蒸馏至 4 步自回归；并提出 OMP 管线，由编程 Agent 把单条演示扩写为多布局任务程序配 MoRA-World 渲染数据。
- **效果**：支持 24 fps 实时 VR 遥操作；在三项桌面与两项移动真机任务上，经 OMP 合成数据训练或微调的策略平均真机成功率从基线的 18% 跃升至 66%。
- **值得看**：把单条演示杠杆放大成高质量真机可用数据、真机成功率翻近四倍，展现了世界模型作“机器人练兵场”的商业潜力。

---

## 六、智能眼镜 / 可穿戴 / 第一人称视觉

> 本周该方向整体公开热度偏淡，仅 3 篇入选论文在 Hugging Face 录得上票记录，其余均未测得公开热度。为保证内容质量、宁缺毋滥，本章精选 9 篇紧扣第一人称视觉、智能眼镜与可穿戴交互的代表性工作。

### 1. EgoUniVerse：用类视频具身表征统一第一人称世界建模

**EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations**
🔥 HF 5 赞 ｜ 💻 [代码](https://github.com/KyungWonCho/EgoUniVerse) ｜ [arXiv:2612.37754](https://arxiv.org/abs/2612.37754)

- **问题**：第一人称视频里佩戴者身体运动同时决定相机轨迹与画面内容，但现有模型往往把视频生成、相机位姿估计与全身姿态重建拆成互不连通的专用模块。
- **做法**：将头部相机轨迹与重力对齐的全身姿态（含视野外肢体）编码为类视频 2D 规范体图，用具身支路耦合预训练视频 Transformer，并在相机-身体姿态流形上做流匹配联合建模。
- **效果**：单模型通吃“首帧+文本联合生成视频/相机/姿态”、“纯视频反推轨迹姿态”和“按给定运动生成视频”三项任务，在 NymeriaPlus 与 Ego-Exo4D 上超越专用估计器与生成器。
- **值得看**：把相机和全身姿态做成“类视频 2D 图”直接借力视频大模型先验，是第一人称多任务统一建模的漂亮范式。

### 2. EgoDays：面向智能眼镜日常助手的跨日记忆基准

**Towards Everyday Egocentric Assistants: Benchmarking Memory Across Recurring Daily Experiences**
Yonsei University ｜ 🔥 HF 5 赞 ｜ [arXiv:2612.32646](https://arxiv.org/abs/2612.32646)

- **问题**：智能眼镜助手面对的是高度重复却每天细节各异的日常生活，现有基准固定短录难以检验记忆系统在数十天相似经历中能否分清“哪天发生了什么”。
- **做法**：提出可扩展框架 EgoSandbox，按可配置日程把既有第一人称视频拼装为跨日记忆流并自动生成带证据问答，据此构建 5 名角色各跨 28 天、含 1,000 道题的 EgoDays 基准。
- **效果**：最强现有记忆方法准确率仅 43.4%（给定证据帧可达 77.7%），分析发现即便关键证据被保留下来，模型仍极易在众多相似日期间张冠李戴。
- **值得看**：精准戳中全天候 AI 眼镜助手落地的真正死穴——不是记不住大事，而是分不清昨天和上周三的日常细节。

### 3. Atlas：面向第一人称世界生成的地图锚定持久空间记忆

**Atlas: Persistent Spatial Memory for Map-Grounded World Generation**
Odyssey ｜ 🔥 HF 3 赞 ｜ 💻 [代码](https://github.com/odysseyml/atlas) ｜ [arXiv:2612.35528](https://arxiv.org/abs/2612.35528)

- **问题**：交互式视频世界模型重访旧地常会生成截然不同的场景，而检索历史帧的开销随时间线性膨胀且在动态场景中很快过期。
- **做法**：提出 Atlas，联合生成第一人称视角与抽象俯视地图，把可扩展记忆单元直接绑定到地图坐标，按空间位置而非时间顺序循环读写与更新。
- **效果**：在 Minecraft 村庄重访测试中，Atlas 准确还原此前见过生物身份的比例达 77%（最强基线最高 21%），并支持动态环境更新与多角色共享同一空间记忆。
- **值得看**：用“自生成俯视图”作空间记忆索引，让记忆开销随地图面积而非时长增长，对 XR 持久世界构建很有启发。

### 4. HeadGaze：仅靠单颗耳机 IMU 在行走中估计自然视线

**HeadGaze: Natural Gaze Estimation While Walking From a Single IMU on Earbuds**
热度未测得 ｜ [arXiv:2612.38292](https://arxiv.org/abs/2612.38292)

- **问题**：用可穿戴 IMU 做低功耗眼动/视线估计以往大多要求用户静止不动或外挂姿态传感器，走路时根本不可用。
- **做法**：利用步行加速度反而蕴含头部朝向信息的洞察，用单颗耳机内置 IMU 配合 LSTM 估计行走中的头部朝向，再经线性头-眼关系映射为相对躯干的自然视线，且仅需耳机加手机即可个性化校准。
- **效果**：在自由观察与多姿态用户实验中，偏航角平均误差 12.9°、俯仰角 10.2°，无需昂贵眼动仪即可在耳机或轻量化智能眼镜上支持基础视线交互。
- **值得看**：把“走路抖动”从干扰变成信号源，为无摄像头、极低功耗的轻量可穿戴交互打开了新思路。

### 5. 智能眼镜操作指导场景下的用户 AI 过度依赖行为研究

**Understanding User Reliance on AI with Smart Glasses in Procedural Tasks**
热度未测得 ｜ [arXiv:2612.40848](https://arxiv.org/abs/2612.40848)

- **问题**：智能眼镜在实时步骤指导中可能给出错误建议，但此前对用户是否过度依赖 AI 的研究多停留在桌面事后问卷，缺乏真实物理任务中的行为信号刻画。
- **做法**：招募 36 名受试者佩戴眼动智能眼镜完成做奶茶与货架组装两项流程任务，分析眼动指标与错误采纳的关系并构建离线过度依赖分类器。
- **效果**：发现“在 AI 推荐物体与正确物体之间来回切视的频率”能有效区分合理拒绝与盲目轻信，但仅靠早期眼动特征预测过度依赖仍接近随机，需结合任务上下文与既往依赖习惯。
- **值得看**：给做智能眼镜主动提示交互的产品团队提供了实证依据——眼动切视是监测人机信任校准的有效窗口。

### 6. LookAhead：提前预测第一人称注意力的转移时机与落点

**Anticipating When and Where Gaze Will Shift**
热度未测得 ｜ [arXiv:2612.36444](https://arxiv.org/abs/2612.36444)

- **问题**：现有第一人称眼动预测模型倾向于紧贴当前注视点输出，往往漏掉真正决定用户下一步意图的大幅注意力跳转。
- **做法**：跨三个第一人称数据集建立世界坐标下的注意力转移基准，提出模块化模型 LookAhead——用眼-头动力学与空间竞争预测“何时转”，结合运动、世界锚定历史注视记忆与球面表征预测“落哪里”。
- **效果**：转移起点预测达 0.70–0.80 AUROC，落点误差较重训后的最强基线缩减 7.4°–8.0°；端到端在每分钟 5 次误报约束下可提前 0.3–0.8 秒预判 24%–30% 的视线跳转。
- **值得看**：提前半秒预知用户要看哪儿，对智能眼镜按需唤醒算力、低延迟渲染和主动提醒都非常实用。

### 7. Ego4Wrist：从头戴第一人称视频合成手腕视角数据

**Ego4Wrist: What the Wrist Sees from Egocentric Videos**
热度未测得 ｜ [arXiv:2612.37306](https://arxiv.org/abs/2612.37306)

- **问题**：机器人操控策略极度依赖能看清手物细节的腕部相机视角，但海量人类第一人称数据集几乎全是头戴视角，视角鸿沟导致数据难以直接复用。
- **做法**：改造预训练视频扩散模型，联合以头戴视频、目标腕部视角的重建场景几何与手物交互线索为条件，并引入几何感知 4D 旋转位置编码对齐大幅视角变换。
- **效果**：合成出保留精细手物交互的高保真腕部视频，将其加入机器人策略训练后有效提升了动作预测精度与下游任务成功率。
- **值得看**：给第一人称可穿戴视频与机器人腕部策略之间架了座低成本数据桥梁。

### 8. 智能眼镜无线铰链：用感应耦合消除镜腿转轴布线

**Inductively Coupled Hinges for Wireless Power and Communication Between Frames of Smart-Glasses**
热度未测得 ｜ [arXiv:2612.38258](https://arxiv.org/abs/2612.38258)

- **问题**：智能眼镜要像普通眼镜一样折叠，穿越铰链的排线长期是兼顾外观纤细、防水密封与弯折寿命的硬件死结。
- **做法**：取消铰链过线，在镜框与镜腿铰链两侧紧邻布置一对工作在 13.56 MHz 频段的感应耦合线圈，无线桥接两侧供电与数据通信。
- **效果**：实测直流到直流无线传能效率达 66%、可安全输出至少 1 W 功率，同时支持 1.695 Mbps 的 NFC 数据链路，单对铰链即可满足智能眼镜功耗与音频级传输需求。
- **值得看**：从底层工业设计切入解决智能眼镜最头疼的铰链可靠性痛点，硬件工程师值得关注。

### 9. CHIME：基于动态位置翘曲的相机可控第一人称交互视频生成

**CHIME: Camera-Controllable Egocentric Interaction Generation via Dynamic Positional Warping**
热度未测得 ｜ [arXiv:2612.36132](https://arxiv.org/abs/2612.36132)

- **问题**：第一人称视角下头部移动与手部操控物体同时改变画面中物体位置，现有生成器很难在自由控制相机轨迹的同时保持手物交互与初始外观一致。
- **做法**：将手部运动统一到公共参考系并预测首帧可见点的三维位移，将其重投影至目标视角以动态更新参考 Token 的位置编码，联合重建、时序对应与几何损失端到端训练。
- **效果**：在 EgoVid 和 EgoDex 上取得最佳配对重建分与最低对齐关节/相机误差，跨场景迁移同样保持最低手部与旋转误差，支持自由相机轨迹生成。
- **值得看**：把场景点运动与相机运动统一进动态位置编码更新，对 XR 内容合成与第一人称数据增强都很实用。
