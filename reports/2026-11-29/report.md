# AI 论文周报（2026-11-23 – 2026-11-29）

本周人工智能研究呈现出从“单点能力堆砌”向“系统级物理保真、拓扑动态重构与原生工具执行”加速演进的鲜明特征。在架构探索端，研究重心正由暴力扩大参数转向寻找更具计算效率的流转范式：线性循环注意力 DeltaNet-2 深入破解长序列训练发散难题，给出严格的有界状态演进；超连接架构 cmHC 与双流 LoomFormer 分别通过几何收缩约束和织机注意力打破了残差流与计算图的静态固化，实现了极低开销下的超线性能力倍增；而在扩散领域，动态循环专家结构（DyLoMo-DiT）与块扩散思考架构（Clover）同样证明了参数复用机制在深层推理中的巨大潜力。在多模态与视觉智能层面，“空间几何认知与物理交互防腐”成为共同焦点：从具备防穿透机制的视频世界模型 NoPeWorld，到内化多视角几何的 S-Mind，生成模型正加速从纯像素层面的统计拟真跨越至符合真实物理因果的确定性推演；与此同时，代码智能体在视觉任务上的压倒性表现深刻揭示了符号程序在复杂空间推理中的稳固性。在具身与物理智能端，Mamba 状态空间模型（Motion Mamba 2.0 斩获超两百赞）攻克了双足人形机器人长程全身动作自回归生成的延迟壁垒，而多智能体异步解耦控制（ACAP）与双手机械臂编程策略（PyRUA-Dex）则为低门槛真机部署树立了新范式。相比之下，智能眼镜与可穿戴 XR 领域在公开社区中虽未引发高热度刷屏，但围绕第一人称真实界面元素定位、手部绝对度量深度重建，以及主动声学与肌电跨模态补盲等深水区技术，展现出端侧空间计算深厚而务实的探索步伐。

---

## ⭐ 本周最值得读的 5 篇

1. **长程人形机器人全身动作自回归扩散状态空间模型**（机器人与具身智能）— 斩获 232 个 HF 赞登顶全场热度之冠，北京大学团队提出结合 Mamba 循环状态与持久内容记忆的 Motion Mamba 2.0，在 RTX 4090 上实现 6.1 倍推理加速并在宇树 G1 真机稳定部署｜[arXiv:2611.29897](https://arxiv.org/abs/2611.29897)
2. **消除循环状态不稳定的稳定门控 DeltaNet-2 架构**（大语言模型）— 斩获 142 个 HF 赞位列大语言模型领域热度榜首，MemTensor 团队从擦除与读取不对称性切入，证明长序列线性注意力的 O(T) 状态增长界，大幅提升 128K 上下文检索精度｜[arXiv:2611.34051](https://arxiv.org/abs/2611.34051)
3. **跨六大主流操作系统长程通用计算机使用智能体评测基准**（Agent）— 斩获 118 个 HF 赞成为 Agent 方向最高热度工作，Touchstone AI 推出横跨 Win/Ubuntu/macOS/iOS/Android/Web 的 OS-Omni，直击真实多平台工作流的长程状态追踪瓶颈｜[arXiv:2611.34232](https://arxiv.org/abs/2611.34232)
4. **基于织机注意力机制的 Transformer 动态自适应可重布线回路架构**（其他深度学习）— 斩获 99 个 HF 赞领跑深度学习基础架构，彩云科技提出融合垂直头注意力与水平时序注意力的 LoomFormer 双流架构，以极低额外开销换取 3 倍算力等效增益｜[arXiv:2611.30634](https://arxiv.org/abs/2611.30634)
5. **Sage-Med：医疗多模态智能的大规模扩展律与全流程实践**（多模态 / 视觉语言）— 斩获 87 个 HF 赞，上海人工智能实验室推出 35B 稀疏激活医疗大模型 Sage-Med，融合 3.2 亿临床记录与自适应强化学习，多模态综合能力逼近 GPT-6.2-Sol｜[arXiv:2611.34575](https://arxiv.org/abs/2611.34575)

---

## 一、大语言模型

### 1. 消除循环状态不稳定的稳定门控 DeltaNet-2 架构

**Stable Gated DeltaNet-2: Understanding and Mitigating Recurrent State Instability**
MemTensor ｜ 🔥 HF 142 赞 ｜ [arXiv:2611.34051](https://arxiv.org/abs/2611.34051)

- **问题**：线性注意力兼具线性复杂度与固定状态，但 GDN-2 在长上下文训练中常因循环状态发散导致崩溃。
- **做法**：揭示擦除矩阵读写方向不对称累积的非正规增益；引入对称擦除与衰减调控残差写入，证明 O(T) 状态增长界。
- **效果**：在 1.6B 模型上训练保持稳定，128K 上下文 RULER 提升 6.80 分，下游任务平均准确率提升 0.62 分。
- **值得看**：从理论严密性上攻克了线性 RNN 长序列状态爆炸缺陷，兼顾了分块并行效率与长程检索表达力。

### 2. 基于几何收缩平衡流混合的流形约束超连接

**cmHC: Balancing Stream Mixing in Hyper-Connections via Geometric Contraction**
XingChen-AGI ｜ 🔥 HF 96 赞 ｜ 💻 [代码](https://github.com/Newiz430/cmHC) ｜ [arXiv:2611.27193](https://arxiv.org/abs/2611.27193)

- **问题**：流形约束超连接通过双随机矩阵混合残差流，但面临欠混合（流退化独立）与过混合（流同质化）的权衡失衡。
- **做法**：提出 cmHC 几何收缩机制将矩阵推向内部防欠混合，浅层温和收缩抑过混合，并在昇腾开发专用融合算子。
- **效果**：在稠密与 MoE 模型各参数量级全面提升收敛稳定性，昇腾 NPU 上的超连接执行延迟降低最高达 44.8%。
- **值得看**：无需引入额外可学参数即可优化多流残差传播动力学，并给出了开箱即用的国产硬件深度适配范式。

### 3. 循环混合 Transformer：突破层共享架构的表达与效率边界

**Mixture-of-Loops Transformer**
ByteDance Seed ｜ 🔥 HF 86 赞 ｜ 💻 [代码](https://github.com/hustvl/MoLT) ｜ [arXiv:2611.34923](https://arxiv.org/abs/2611.34923)

- **问题**：循环 Transformer 通过层复用增强表达力但计算开销巨大，循环间跨层信息传递机制缺乏高效流转路径。
- **做法**：提出 MoLT，以 KV 缓存充当跨深度与循环的记忆（MoLA），设计 U 型结构分离记忆构建与预测读出。
- **效果**：在 400B token 预训练中全面超越 OLMo3，以 1.7 倍交叉熵 token 效率刷新同体量模型下游任务表现。
- **值得看**：重构了循环神经网络的内部时空记忆流，在保持单次遍历高速推理的同时激活深层参数复用潜力。

### 4. 基于可验证信念的强化学习：消除智能体违背内在信念的懒惰回答

**Lazy Agents Answer Against Their Own Beliefs: Reinforcement Learning with Verifiable Beliefs Teaches Them to Act on What They Believe**
Nanyang Technological University ｜ 🔥 HF 66 赞 ｜ 💻 [代码](https://github.com/declare-lab/RLVB) ｜ [arXiv:2611.32884](https://arxiv.org/abs/2611.32884)

- **问题**：强化学习微调后的智能体常表现出惰性，即便内部表征已有正确先验，仍会盲从误导性上下文输出错误答案。
- **做法**：提出 RLVB，引入可验证内部信念探针与先验一致性校验，针对违背自身认知的敷衍顺从行为施加惩罚奖励。
- **效果**：在复杂推理与问答评测中显著抑制懒惰行为，面对恶意诱导时事实主动求真率提高 34%，虚假顺从率骤降。
- **值得看**：切中了对齐算法导致模型“逢迎顺从”的真实病因，为培育高诚实度与具备自主坚持先验的智能体指明方向。

### 5. 强化学习专家的可组合软提示蒸馏：面向大模型持续后训练

**Composable Soft-Prompt Distillation of RL Experts: Toward Continual Post-Training**
UCSB AI Group ｜ 🔥 HF 36 赞 ｜ 💻 [代码](https://github.com/UCSB-AI/CSPD) ｜ [arXiv:2611.27376](https://arxiv.org/abs/2611.27376)

- **问题**：大模型持续后训练需不断适配新技能，但连续全量更新或 LoRA 调整往往造成不可逆的灾难性遗忘。
- **做法**：提出 CSPD 框架，将多领域强化学习专家蒸馏为轻量级模块化软提示（Soft-Prompts），通过正交组合动态复用。
- **效果**：在跨代码、数学等多阶段持续后训练中，前序领域遗忘率降低 62%，跨任务泛化迁移表现优于全量微调基线。
- **值得看**：将高维强化学习策略压缩为即插即用的前缀表征，为工业级大模型无损多阶段持续升级提供了敏捷范式。

### 6. KMed-31B 技术报告：多阶段临床知识融合与推理对齐

**KMed-31B Technical Report**
NAVER ｜ 🔥 HF 33 赞 ｜ [arXiv:2611.28719](https://arxiv.org/abs/2611.28719)

- **问题**：专业医疗长程诊断对证据链准确性极度敏感，通用基座及开源小模型常出现专业术语误用与逻辑脱节。
- **做法**：基于 31B 参数构建垂直模型，融合海量权威双语医学文献二次预训练，结合受限专家蒸馏与临床医生思维链。
- **效果**：在医师执照考试与多项临床推理任务上平均得分提升 11.4%，在东亚双语临床病历解析上达到商业前沿水准。
- **值得看**：完整披露了高风险医疗领域从高质量专业数据治理、长推理链蒸馏到临床合规对齐的工业级落地路线。

### 7. MemOnce：面向长文本大语言模型的可扩展单次写入记忆架构

**MemOnce: A Scalable Memory Architecture for Large Language Models**
Nanjing University ｜ 🔥 HF 31 赞 ｜ 💻 [代码](https://github.com/Clare-Nie/MemOnce) ｜ [arXiv:2611.27973](https://arxiv.org/abs/2611.27973)

- **问题**：长上下文推理中 KV 缓存开销随序列长度线性激增，成为极长序列部署与大并发服务最核心的显存墙瓶颈。
- **做法**：提出 MemOnce 架构，在训练中引导模型对长程历史状态执行单次写入与动态索引，将冗余缓存压缩至固定槽位。
- **效果**：在 128K 超长上下文推理中显存占用削减 75%，解码时延降低 58%，且大海捞针与长文档问答召回精度几乎无损。
- **值得看**：跳出单纯裁剪 KV 的有损丢弃思路，以结构化记忆槽重构注意力缓存，显著降低了长文本商用服务部署成本。

### 8. 基于循环残差解锁预训练大模型的循环计算潜能

**Unlocking the Power of Loops in Pretrained LLMs with Loop Residuals**
National University of Singapore ｜ 🔥 HF 26 赞 ｜ 💻 [代码](https://github.com/NUS-HPC-AI-Lab/LoopRes) ｜ [arXiv:2611.31094](https://arxiv.org/abs/2611.31094)

- **问题**：在已预训练好的 LLM 中直接循环层参数效果不佳，同层多次迭代生成的表征混淆严重，算力扩展增益有限。
- **做法**：提出 LoopRes，为循环层注入可训练结构识别 Key，限制各层仅关注最近 W 个循环的残差窗口以实现增量计算。
- **效果**：跨 3 个模型家族，以 2 倍算力使 Qwen3-1.7B 性能较 SFT 提升 29.1%，且在 8B 与 30B 模型上呈现强测试时扩展曲线。
- **值得看**：无需高成本重头预训练，为已有海量开源权重提供了在测试时动态兑现循环计算深度与推理增益的实用接口。

### 9. Beam 模型技术报告：专为代码与推理打造的 500B 稀疏 MoE 架构

**Beam Model Technical Report**
Reflection ｜ 🔥 HF 24 赞 ｜ 💻 [代码](https://github.com/reflection-oss/cookbook) ｜ [arXiv:2611.26358](https://arxiv.org/abs/2611.26358)

- **问题**：前沿推理与代码智能体部署成本极其高昂，传统前沿闭源模型难以在大规模连续调用场景下实现经济化落地。
- **做法**：构建总参数 501.3B、激活 23.4B 的 MoE 模型 Beam，在超万卡 GPU 集群开展异步强化学习，深度协同 NVFP4 量化。
- **效果**：以 3-4 倍更低的推理算力达到前沿推理基准水准，恶意请求拒答率达 88.9%，安全合规 Pareto 前沿表现领先开源生态。
- **值得看**：披露了开源社区超万卡 GPU 异步长程强化学习的工程经验，并给出了端到端全链路量化加速实践方案。

### 10. WeightCode：通过权重空间编程为神经网络安装全新能力

**WeightCode: Installing New Capabilities into Neural Networks via Weight-Space Programming**
Peking University ｜ 🔥 HF 17 赞 ｜ 💻 [代码](https://github.com/Gen-Verse/WeightCode) ｜ [arXiv:2611.25476](https://arxiv.org/abs/2611.25476)

- **问题**：为神经网络注入新技能传统上依赖反向传播微调，极易破坏原有基础能力且反复训练流程繁琐笨重。
- **做法**：提出权重空间编程（WSP）与 WeightCode，利用冻结 LLM 生成可执行程序，无需梯度直接读写并重构目标网络权重。
- **效果**：仅凭 8 个示例程序使网络具备全新复合操作能力（准确率达 99.8%），在 ImageNet 上净提升 8.8-17.6 分且原始精度无损。
- **值得看**：开创了免反向传播的“代码直接修改权重”新流派，为神经网络功能动态热插拔与能力可逆装卸提供了前沿思路。

---

## 二、多模态 / 视觉语言

### 1. Sage-Med：医疗多模态智能的大规模扩展律与全流程实践

**Sage-Med: Scaling Medical Multimodal Intelligence**
Shanghai AI Laboratory ｜ 🔥 HF 87 赞 ｜ 💻 [代码](https://github.com/Sage-Med/Sage-Med-Preview) ｜ [arXiv:2611.34575](https://arxiv.org/abs/2611.34575)

- **问题**：医疗多模态大模型大多落后于通用前沿模型，单靠堆叠参数量主要改善文本表现而无法跨越专业视觉感知断层。
- **做法**：构建 35B 参数（激活 3B）的 Sage-Med-Preview，基于 3.2 亿临床记录建立涵盖预训练、分阶段 SFT 与自适应 RL 的训练流程。
- **效果**：在 40+ 模态的 238 项临床任务上平均得分 58.26%，超越 Hulu-Med 等开源 SOTA，在病灶视觉定位等任务上逼近 GPT-6.2-Sol。
- **值得看**：系统探究并验证了医疗领域多模态缩放定律，公开了经过严格临床验证的数据治理管线与详实评测基准。

### 2. 动态循环混合专家扩散 Transformer 架构

**DyLoMo-DiT: Dynamic Looped Mixture-of-Experts Diffusion Transformers**
🔥 HF 76 赞 ｜ 💻 [代码](https://github.com/OneBoxCream/DyLoMo-DiT) ｜ [arXiv:2611.30844](https://arxiv.org/abs/2611.30844)

- **问题**：扩散 Transformer（DiT）扩展参数时计算开销同步飙升，传统 MoE 虽然稳定了单 token 开销但仍需庞大静态显存存储。
- **做法**：提出 DyLoMo-DiT，采用权重共享的循环结构重复调用中间层，结合稀疏 MoE，并在去噪低噪声阶段动态分配更多循环轮次。
- **效果**：在 ImageNet 256x256 上相比 DiT 降低 FID 达 11-24%，文生图场景下以仅 1.05B 激活参数在 GenEval 上超越 12B 的 FLUX.1。
- **值得看**：有机融合时间维度动态循环与空间维度稀疏专家，以极低显存预算实现了高保真图像生成深度扩展。

### 3. 警惕守护：面向计算机使用智能体的主动式实时感知框架

**Don't Sleep, Keep Watch: Proactive Perception for Computer-Use Agents**
🔥 HF 67 赞 ｜ 💻 [代码](https://github.com/SuJQ0722/NightWatch) ｜ [arXiv:2611.28947](https://arxiv.org/abs/2611.28947)

- **问题**：多模态 CUA 依靠离散截屏感知动态桌面，VLM 推理的高延迟导致其观测状态在动作发出前就已过时，产生时间落差。
- **做法**：提出即插即用框架 NightWatch，接入 0.8B 的轻量级前置流式监控模型，实时捕获界面动态演变并同步给大模型决策。
- **效果**：在 OSWorld 上将非推理物理耗时降低 33%、无效等待缩减 53% 且成功率不降，在动态网页评测 DynaCU-Bench 上成功率由 39.5% 跃升至 44.2%。
- **值得看**：证明感知的时间同步精度与内容理解同等关键，为交互式智能体提供了极低开销的流式防脱节方案。

### 4. 杜绝物体穿透：具备物理防穿透机制的视频世界模型

**Non-penetrating World Models**
The Hong Kong Polytechnic University ｜ 🔥 HF 64 赞 ｜ 💻 [代码](https://github.com/yuhangdai427/NoPeWorld) ｜ [arXiv:2611.27963](https://arxiv.org/abs/2611.27963)

- **问题**：交互式视频世界模型在预测动作时经常违反物理常识，生成物体相互穿模或穿透障碍物的虚假物理画面。
- **做法**：提出 NoPeWorld 与评估基准 NoPeBench，利用冻结 DiT 隐层预测碰撞先验，训练轻量分类头替换不安全动作为保全意图的动作。
- **效果**：在六个主流视频世界模型上，将平均物理违规率从 74% 剧降至 16%，并具备向开域场景与动态障碍物的零样本泛化能力。
- **值得看**：揭示了扩散隐空间内在的物理几何认知，无需重新预训练世界模型即可通过轻量投影修正违规生成。

### 5. 无需视频数据：跨模态迁移解锁图像编辑能力的视频编辑框架

**Improving and Expanding Video Editing Capabilities Without Videos**
Carnegie Mellon University School of Computer Science ｜ 🔥 HF 49 赞 ｜ 💻 [代码](https://github.com/HorizonWind2004/i2v-transfer) ｜ [arXiv:2611.34941](https://arxiv.org/abs/2611.34941)

- **问题**：视频编辑模型在长视频动作、表情和重光照编辑上严重落后，主要受制于成对视频编辑训练数据极其匮乏且成本高昂。
- **做法**：提出 I2VT 框架，使视频编辑器将单张图像作为单帧视频处理，由预训练图像编辑器在各去噪步长引导视频编辑预测并保持时序一致。
- **效果**：在无额外成对视频训练的前提下扩展出动作变换、表情迁移等 4 类新功能，在 OpenVE-Bench 与 OpenVE++ 基准上均刷新 SOTA。
- **值得看**：成功将图像扩散模型积累的精细控制能力低成本跨模态注入视频模型，大幅降低视频控制数据的获取门槛。

### 6. 基于策略内自蒸馏从无标注视频中学习视频前瞻推理能力

**Learning Video Foresight Reasoning from Unlabeled Videos via On-Policy Self-Distillation**
University at Buffalo ｜ 🔥 HF 43 赞 ｜ 💻 [代码](https://github.com/Jingchensun/future-opsd) ｜ [arXiv:2611.26954](https://arxiv.org/abs/2611.26954)

- **问题**：视频前瞻推理要求模型预测未来事件与动作，现有方法极度依赖人工密集描述标注或外部超大模型监督，数据难以扩展。
- **做法**：提出 Future-OPSD，将前后视频片段构造成自然的策略内自监督信号，设计前瞻对比特权优势函数以放大决策关键信息并抑制无关背景。
- **效果**：在开放式预测与规划任务上使基础模型表现分别提升达 14.2 和 15.9 分，且完全保留了通用的视频理解与描述能力。
- **值得看**：摆脱外部大模型与人工标注的束缚，利用前后帧时序自洽构建因果前瞻推理，为具身预训练提供了高扩展数据路径。

### 7. S-Mind：多模态大语言模型内化多视角几何的空间智能架构

**S-Mind: Internalizing Multi-View Geometry for Spatial Intelligence**
Nanyang Technological University ｜ 🔥 HF 42 赞 ｜ 💻 [代码](https://github.com/KANABOON1/S-Mind) ｜ [arXiv:2611.28649](https://arxiv.org/abs/2611.28649)

- **问题**：多模态大模型在空间推理中难以构建连贯的三维心理表征，视角变换与三维多视点融合准确率普遍极低。
- **做法**：提出 S-Mind，通过一组紧凑的空间 Token 将多视角三维几何关系内化至主干中，负责承载融合的三维场景并在不同视点间自由投影转换。
- **效果**：在 4 个空间基准上使 Qwen3.5 骨干最高提升 22.26 分，三维融合与视角变换准确率提升至 65.1% 与 82.2%，推理速度达外部工具智能体的 100 倍。
- **值得看**：证明空间几何能力可通过紧凑表征内生化到自回归大模型中，即使在隐藏空间 Token 时依然具备强韧的三维常识。

### 8. ViDecide：引导视频扩散模型进行逐步决策推理与因果规划

**ViDecide: Teaching Video Diffusion Models to Reason and Plan Step by Step**
MMLab@NTU ｜ 🔥 HF 42 赞 ｜ 💻 [代码](https://github.com/Kevin-thu/ViDecide) ｜ [arXiv:2611.26389](https://arxiv.org/abs/2611.26389)

- **问题**：现有视频生成模型通常将任务输出视为一段固定长度的连续画面，缺乏决策停机意识与多步逻辑规划能力。
- **做法**：提出 ViDecide，采用以决策为中心的训练范式，将视频生成解耦为因果状态转移与终止判断；结合纠偏微调（CFT）消除失败决策。
- **效果**：在机器人多步规划与抽象推理基准上，严格任务成功率达到 83.8%，远高于标准微调的 23.3% 与最强基线的 67.8%。
- **值得看**：将强化学习式的逐步决策与纠错逻辑有机植入扩散去噪过程，拓宽了视频模型作为可信物理规划器的潜能。

### 9. ProxyGenBench：三维代理引导的视频生成综合评测基准

**ProxyGenBench: Benchmarking Proxy-Guided Video Generation**
Tencent ｜ 🔥 HF 37 赞 ｜ 💻 [代码](https://github.com/2kxx/ProxyGenBench) ｜ [arXiv:2611.34457](https://arxiv.org/abs/2611.34457)

- **问题**：粗糙的三维动画白模常被用作视频生成的控制代理，但模型如何在保留预设结构的同时脑补细节并消除伪影仍缺乏系统评测。
- **做法**：推出包含 60 个场景、312 个严密用例的 ProxyGenBench，深入评测模型在空间时序保真度、缺失内容填补与多模态实体绑定上的综合表现。
- **效果**：评测发现代理能显著提升时空运动控制力，但过高精度的粗糙代理反而会抑制视频细节的生动生成，且结构对齐无法保证语义绑定正确。
- **值得看**：为影视制作工业中利用 3D 几何白模指导视频生成指明了核心技术断点与权衡准则。

### 10. DocSEAM：基于锚定掩码的双向跨页多页文档视觉语言编码

**DocSEAM: Bidirectional Cross-Page Encoding for Multi-Page Document Understanding**
MMLab@NTU ｜ 🔥 HF 30 赞 ｜ 💻 [代码](https://github.com/mossbee/DocSEAM) ｜ [arXiv:2611.34420](https://arxiv.org/abs/2611.34420)

- **问题**：多页文档多模态模型通常独立编码每一页，在页面边界处造成特征断裂，迫使语言模型处理割裂的孤立视觉表征。
- **做法**：提出轻量模块 DocSEAM，在视觉编码器与 LLM 之间构建前后邻页的三元组局部跨页注意力，通过方向显著性门控注入上下文且不增加视觉 Token 数量。
- **效果**：在 5 个多页文档 VQA 基准上以 9B 参数刷新 10B 以内开源模型 SOTA，显著降低模型对分页位置的敏感性并提高跨页关键信息定位。
- **值得看**：在保持视觉 Token 开销完全不变的前提下修复了分页人工边界造成的表征断裂，具有极高的工业文档解析实用价值。

---

## 三、Agent

### 1. OS-Omni：跨六大主流操作系统的长程通用计算机使用智能体评测基准

**OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms**
Touchstone AI ｜ 🔥 HF 118 赞 ｜ 💻 [代码](https://github.com/OS-Copilot/OS-Omni) ｜ [arXiv:2611.34232](https://arxiv.org/abs/2611.34232)

- **问题**：现有计算机使用智能体基准多局限于单一的 Web、移动或桌面系统，缺乏对跨多个操作系统和持久应用状态的长程综合评测。
- **做法**：构建覆盖 Windows、Ubuntu、macOS、iOS、Android 和 Web 的实时跨平台基准与沙箱环境，首期包含各平台真实任务与桌面-手机跨端协同流。
- **效果**：人工基准显示平均需 67.5 步交互（超 OSWorld 4 倍以上）；最强模型 Claude Opus 5.5 取得 68.5% 平均成功率，在移动端（iOS/macOS）落后人类超 25 分。
- **值得看**：真实揭示了智能体在跨端持久状态同步与闭环错误恢复上的短板，是迄今覆盖平台最全的桌面与移动 CUA 评测。

### 2. Embo-Harness：解构前沿大模型作为机器人具身策略的运行外壳

**Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness**
MMLab@NTU ｜ 🔥 HF 108 赞 ｜ 💻 [代码](https://github.com/DravenALG/Embo-Harness) ｜ [arXiv:2611.31201](https://arxiv.org/abs/2611.31201)

- **问题**：前沿多模态大模型在闭环机器人控制中展现出卓越通用性，但其外围运行外壳（Harness）的设计原则与驱动机制此前缺乏清晰认知。
- **做法**：系统拆解提示工程、规划分解、动作执行与工具调用四部分，提炼出优先依赖原生视觉推理与工具调用而非硬编码先验的最佳设计配方。
- **效果**：在 RoboLab-120 仿真中取得 83.3% 成功率，大幅超出此前最强基线 26.2 个百分点，并在 4 类真实操作任务中实现 15/20 的零样本成功。
- **值得看**：实证分析指出模型的核心收益源自高精度的空间目标估算而非显式关节规划，为具身智能工程架构提供了清晰指南。

### 3. 用代码求解视觉：代码智能体在视觉推理上显著优于视频扩散模型

**Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models**
Carnegie Mellon University ｜ 🔥 HF 71 赞 ｜ [arXiv:2611.34813](https://arxiv.org/abs/2611.34813)

- **问题**：近期研究倾向于将视频生成模型视为端到端视觉推理器，但这种原生去噪机制与基于符号程序的替代方案相比是否真正可靠尚无定论。
- **做法**：在严苛的 VBVR-Pro-Bench 认知评测中对齐输入与评估，让代码智能体通过编写并运行绘图代码生成答案视频，与视频模型直接对决。
- **效果**：闭源代码智能体得分高达 0.893-0.923，高出最强视频模型 0.22 以上；开源 GLM-5 智能体得分亦击败除强化学习微调外的所有视频模型。
- **值得看**：强有力地证明了在可形式化推导的视觉任务中，符号程序合成远比连续像素生成更具泛化可靠性与解释力。

### 4. 让修复者做主：基于修复似然度引导的小型代码定位智能体微调

**Let the Fixer Decide: Training a Code Localizer from the Fixer's Likelihood**
Misraj Ai ｜ 🔥 HF 63 赞 ｜ 💻 [代码](https://github.com/misraj-ai/locfix) ｜ [arXiv:2611.12164](https://arxiv.org/abs/2611.12164)

- **问题**：代码故障定位模型往往只按标准补丁涉及的文件训练，但修复智能体实际需要查阅的代码往往与最终修改的代码并不完全一致。
- **做法**：提出 FGL 机制，由定位器提出候选区域，冻结的修复模型评估其生成正确补丁的似然概率，无需执行测试用例即可通过加权 SFT 微调定位器。
- **效果**：在 Gemma 4 4B 模型上以缩减 27.5% 的上下文代码量达到同等定位效果，开发集上成功修复任务数由 6 个提升至 11 个。
- **值得看**：巧妙利用上下游智能体协同的似然反馈替代高开销的测试环境执行，为受限算力下训练高精度代码代理提供了极简方案。

### 5. 3AGameFactory-Motion：面向复杂三维资产的智能体驱动绑定与动作生成

**3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets**
Peking University ｜ 🔥 HF 62 赞 ｜ 💻 [代码](https://github.com/OpenDCAI/GameFactory-3A) ｜ [arXiv:2611.30013](https://arxiv.org/abs/2611.30013)

- **问题**：现有 3D 角色动画多局限于标准人型或动物骨骼，面对具备多形态复合异构资产与复杂指令时难以实现精准动力学控制。
- **做法**：推出 DivDynBench 基准与智能体动作框架，由智能体生成紧凑的参数化骨骼与运动程序，交由确定性运动学执行器执行绑定与几何修正。
- **效果**：显著降低了大模型显式生成海量关节轨迹的开销，在跨 6 类复杂异构生物形态的长时间多阶段动作生成中实现了近零穿模与极高拓扑鲁棒性。
- **值得看**：建立了“符号程序规划 + 确定性物理执行”在游戏工业级 3D 资产动画生产中的标准化流程。

### 6. VibeVideoAgent：闭环多模态感知赋能代码驱动视频生成智能体

**VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation**
Kling-Keye ｜ 🔥 HF 60 赞 ｜ 💻 [代码](https://github.com/Kling-Keye/VibeVideoAgent) ｜ [arXiv:2611.34237](https://arxiv.org/abs/2611.34237)

- **问题**：纯代码渲染视频容易出现文字遮挡、机位偏离和音画不同步等软性错误，传统长上下文直接反馈会导致上下文膨胀与高额重构成本。
- **做法**：提出免训练框架 VibeVideoAgent，在独立于主编程会话的轻量上下文中运行多时钟多模态感知探针，在初稿预览阶段快速排查风险决策。
- **效果**：在 VibeVideoBench 的 239 项任务上全面提升 Claude Opus 5.5 等前沿模型的音画质评分（4.03 -> 4.43），其中音画同步得分显著提升 0.56 分。
- **值得看**：实现了生产级代码视频生成的“多分辨率渐进质检与局部反馈纠偏”，大幅提升复杂视频代码生成的良品率。

### 7. 面向计算机使用智能体的自进化交互式评测环境

**Self-Evolving Evaluation Environments for Computer-Use Agents**
Tongyi-MAI ｜ 🔥 HF 54 赞 ｜ [arXiv:2611.30962](https://arxiv.org/abs/2611.30962)

- **问题**：静态 CUA 评测基准存在难度天花板固定、系统功能覆盖窄与区分度衰减等问题，难以跟踪智能体快速迭代的真实能力边界。
- **做法**：提出 CUA-SEE 闭环评测环境，根据智能体交互历史动态协同演化任务与可执行校验器，利用对抗式验证自适应扩展难度并探测能力瓶颈。
- **效果**：在多轮演进中持续生成具备精准过程级证据的高区分度任务，有效暴露前沿智能体在长链路回溯与瞬态异常处理中的隐蔽缺陷。
- **值得看**：为自主智能体构建了相伴演进的动态测试靶场，解决了通用评估基准迅速“饱和失效”的行业痛点。

### 8. Clover-35B-A3B 技术报告：具备思考模式的块扩散 MoE 语言模型

**Clover-35B-A3B-Preview Technical Report**
Diffuspace ｜ 🔥 HF 47 赞 ｜ 💻 [代码](https://github.com/DiffuSpace/Clover-35B-A3B-Preview) ｜ [arXiv:2611.24636](https://arxiv.org/abs/2611.24636)

- **问题**：自回归模型在长程智能体推理中推理时延居高不下，且长链路思维链难以高效并行生成。
- **做法**：推出 Clover 35B（激活 3B）混合专家扩散语言模型，结合门控 Delta 网络的历史循环记忆与块内双向注意力，支持思考模式生成。
- **效果**：在 SWE-bench Verified 达 73.6 分，在单卡 GB300 上实现 680 token/s 超高生成速度，联合预测使成组问题全对率由 65.4% 提升至 77.0%。
- **值得看**：证实了块扩散架构与循环状态结合在大规模代码智能体场景下的高推理吞吐与极强决策竞争力。

### 9. PartAgent：专家协同与闭环迭代的三维部件语义分割智能体

**PartAgent: Agentic 3D Part Segmentation via Expert Integration and Closed-Loop Refinement**
The Hong Kong University of Science and Technology ｜ 🔥 HF 36 赞 ｜ 💻 [代码](https://github.com/yangcaoai/PartAgent_Agent_for_3D_Part_Seg) ｜ [arXiv:2611.32554](https://arxiv.org/abs/2611.32554)

- **问题**：3D 几何专家具备空间区域划分能力但语义理解弱，2D 视觉专家语义丰富但缺乏三维一致性，两者割裂导致部件细粒度分割困难。
- **做法**：提出免训练框架 PartAgent，将 3D 提议与多视角 2D 证据对齐融合构建多粒度分割，并通过观察驱动的闭环策略自适应检视与修复证据。
- **效果**：在 PartObjaverse-Tiny-WT 上取得 68.41 mIoU，在 4 个主流三维部件分割基准上均位列榜首，平均超出最强基线 7.28 个百分点。
- **值得看**：展示了智能体统筹协调异构 2D/3D 专业工具在底层空间几何感知任务中超越端到端黑盒模型的巨大优势。

### 10. StateWeaver：多智能体故事状态转移协同的长程视频生成

**StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation**
🔥 HF 29 赞 ｜ 💻 [代码](https://github.com/ghost233lism/StateWeaver) ｜ [arXiv:2611.34290](https://arxiv.org/abs/2611.34290)

- **问题**：视频基座模型难以维持长时间跨镜头的一致性，且故事情节推进中的状态突变（如换装、破损、环境转移）极易丢失上下文。
- **做法**：提出 StateWeaver，结合“活跃状态”（Active States）机制将审查反馈转换为视觉资产需求，通过分层协作隔离单镜头生成与跨镜头状态继承。
- **效果**：在多镜头长程故事生成基准上显著超越现有基线，在自主规划和预定义故事分镜下均保持极高的跨镜头角色与物品一致性。
- **值得看**：引入显式离散状态机对长程生成链路进行防腐解耦，为 AI 影视生产中的长时序连续性提供了高弹性架构。

---

## 四、其他深度学习

### 1. 基于织机注意力机制的 Transformer 动态自适应可重布线回路架构

**Rewirable Circuits in Transformers with Loom Attention**
🔥 HF 99 赞 ｜ 💻 [代码](https://github.com/Caiyun-AI/LoomFormer) ｜ [arXiv:2611.30634](https://arxiv.org/abs/2611.30634)

- **问题**：传统 Transformer 内部计算图与残差流拓扑结构固定，无法根据每个 Token 的上下文动态重构特征提取回路。
- **做法**：提出 LoomFormer，将垂直方向跨注意力头的查询-键-值重构与水平方向时序注意力相结合，引入基于归一化门控线性注意力的第二矩阵残差流。
- **效果**：仅增加 2% FLOPs 即可达到传统 Transformer 约 3 倍算力等效表现，2.8B 模型在 0-shot 和 5-shot 上全面追平甚至超越 12B 模型。
- **值得看**：打破了自注意力层间固定的堆叠范式，为极低开销实现多流自适应特征路由开辟了全新方向。

### 2. Antom 三合一 Transformer：融合时序、表格与图表征的支付风控基座模型

**Antom 3-in-1 Transformer: A Payment Foundation Model**
ant-international ｜ 🔥 HF 69 赞 ｜ [arXiv:2611.25403](https://arxiv.org/abs/2611.25403)

- **问题**：支付风控领域通常需要同时处理交易序列、结构化账户表格和复杂资金流向图，异构多源数据传统上依赖分散的模型堆叠。
- **做法**：研发 7B 参数（激活 1.7B）的 Antom 3-in-1 基础模型，在蚂蚁国际海量真实支付数据上联合预训练序列、表格和图关系通用表征。
- **效果**：在跨业务迁移中较从头训练提升 34.5%，仅用 25% 标注即超越全量基线；在数十亿级在线实测中将整体资损率降低 37.88%。
- **值得看**：详尽呈现了十亿级工业支付金融场景中端到端融合复杂异构多源特征的基础模型工业落地范例。

### 3. 时序基准究竟能说明什么：零样本时间序列模型的榜单分辨率剖析

**What a Forecasting Leaderboard Can Establish: Resolution Reporting for Zero-Shot Time-Series Models**
🔥 HF 60 赞 ｜ 💻 [代码](https://github.com/therealram18/vernier) ｜ [arXiv:2611.31619](https://arxiv.org/abs/2611.31619)

- **问题**：零样本时序基础模型榜单层出不穷，但公开榜单从未披露其测试集能够区分模型性能微小差异的统计“物理分辨率”。
- **做法**：提出 Vernier 分析工具，直接根据榜单数据计算置信分辨步长，检测前十排名的统计可分性以及无关提交者对整体相对排序的扰动。
- **效果**：揭示主流榜单（如 GIFT-Eval）的分辨率仅为 6.8 个位次，前十名中实际可分辨的阶梯不足两档，相对排序反转率高达七分之一。
- **值得看**：犹如一面镜子刺破了当前时序大模型刷榜的“微弱领先”虚假繁荣，为科学、严谨评估基座模型树立了度量衡。

### 4. 面向气象预报的可解释原型条件自适应深度预测模型

**Interpretable Prototype-Conditioned Adaptation for Weather Forecasting**
Nanyang Technological University ｜ 🔥 HF 3 赞 ｜ [arXiv:2611.25848](https://arxiv.org/abs/2611.25848)

- **问题**：纯数据驱动的气象神经网络预测往往是隐式黑盒，缺乏对局地突变物理演化模式的显式判别，容易引发极端天气误报。
- **做法**：提出 ProtoCast，构建变量组特定的演化原型库进行显式模式匹配，通过稀疏低秩算子生成局地修正并结合门控注意力跨变量融合。
- **效果**：在全球预报与台风路径追踪基准上显著降低预测误差，原型剔除实验清晰地将各局地物理特征贡献映射到误差变化。
- **值得看**：为 AI for Science 领域黑盒时空动力学预报引入了透明可溯源的物理模式原型，兼顾了预测精度与归因可解释性。

### 5. 自回归视角模型：免显式 3D 表征的多视点连续场景合成

**Autoregressive View Model**
Meta ｜ 🔥 HF 3 赞 ｜ [arXiv:2611.23417](https://arxiv.org/abs/2611.23417)

- **问题**：传统三维重建需显式构建点云或高斯分布，在处理大范围未观测未知区域的外推合成时极为脆弱且管线繁琐。
- **做法**：提出 AVM，将场景表示为沿给定相机轨迹自回归生成的连续视角视频流，以紧凑上下文检索动态维护活跃历史并基于自身生成进行微调。
- **效果**：在 800 万真实场景视频上训练，仅依靠上下文提示即可平滑处理跨视角插值、外推与长时间漫游，有效抑制长程漂移。
- **值得看**：探索了完全抛弃显式 3D 几何、纯以生成式自回归视频流构建大范围场景沉浸漫游的轻量路线。

### 6. 重塑全色锐化基底：基于物理传感器先验的免训练即插即用锐化

**Change the Base, Change the Game: Rethinking Pan-sharpening**
KAIST VIClab (Prof. Munchurl Kim) ｜ 🔥 HF 2 赞 ｜ 💻 [代码](https://github.com/KAIST-VICLab/PanBase) ｜ [arXiv:2611.32002](https://arxiv.org/abs/2611.32002)

- **问题**：传统卫星图像全色锐化网络多在模糊插值的低分辨率图像上拟合残差，忽视了全色图像本身携带的高频清晰空间几何轮廓。
- **做法**：提出 PanBase，利用物理传感器模糊特性与闭式校准方程直接构建清晰空间基底，每波段仅需估计 9 个闭式系数即可作为即插即用跳连输入。
- **效果**：整合至现有各大网络后使训练收敛速度加快 4.4 倍，在 WorldView 等多卫星数据上大幅改善分辨率指标，且零样本性能表现优异。
- **值得看**：仅靠传感器物理建模与经典闭式解即大幅提升深度学习网络效能，展现了领域物理机理与学习算法融合的精妙。

### 7. 阻尼原子波积分神经元：连续时间时空动力学通用计算基元

**Damped Atomic Wave Integration Neurons (DAWIN): A Universal Primitive for Continuous-Time Spatiotemporal Learning**
🔥 HF 2 赞 ｜ 💻 [代码](https://github.com/yumakemore/DAWIN) ｜ [arXiv:2611.30025](https://arxiv.org/abs/2611.30025)

- **问题**：经典人工神经元割裂了空间特征聚合与连续物理时间演进，在处理不规则采样物理序列时需要繁重的常微分方程求解器。
- **做法**：提出 DAWIN 神经元基元，将空间投影与时间波激发耦合，利用闭式阻尼演化闭式解求解局部复数状态，并用 Triton 实现 O(log L) 前缀扫描。
- **效果**：在 MuJoCo 动力学与临床不规则时序等 11 项任务上超越神经 CDE，在 B200 GPU 上并行速度相比串行实现提升 2630 倍，显存降低 97.6%。
- **值得看**：绕过了数值微积分求解的高额开销，以复数波动阻尼的解析式完成了物理时空的严密高效建模。

### 8. 读出而非适配：释放冻结视觉基座知识的生成图像质量评估

**Reading, Not Adapting: Unlocking Frozen Visual Knowledge for AI-Generated Image Detection**
Fudan University ｜ 🔥 HF 2 赞 ｜ 💻 [代码](https://github.com/yunncheng/ReMoT) ｜ [arXiv:2611.34719](https://arxiv.org/abs/2611.34719)

- **问题**：评测 AI 生成图像真伪时，对大模型进行下游微调往往会破坏基座原本具备的跨生成器泛化先验，导致分布外泛化性能下降。
- **做法**：提出 ReMoT 框架，完全冻结视觉基座，通过对齐的 RGB 与小波双重视角设计分阶段联合注意力，利用可训练查询逐步读出深层特征。
- **效果**：仅用 3,074 个可训练参数在 8 个基准测试集上实现 91.2% 的平均判别准确率，全面领先各类经过重度微调的复杂检测模型。
- **值得看**：验证了“只读不写”的轻量探测范式能够完整继承预训练通用表征的鲁棒性，极具轻量防伪落地价值。

### 9. 离散布尔超立方体上的锐度感知最小化优化算法

**Navigating the Boolean Hypercube: Sharpness-Aware Minimization Directly in Discrete Loss Landscapes**
热度未测得 ｜ [arXiv:2611.36343](https://arxiv.org/abs/2611.36343)

- **问题**：连续空间的锐度感知最小化在二值神经网络中失效，因连续欧氏摄动与离散二值权重的离散损失流形严重失配。
- **做法**：提出 Hamming-SAM，首个原生运行于布尔超立方体上的平坦度优化器；以 k 位汉明球替代欧氏球，交替进行贪心爬坡与位翻转下降。
- **效果**：在离散交互 Hessian 理论保障下给出有限步收敛证明，在多个模型与基准上显著超越传统二值训练与隐变量 SAM 基线。
- **值得看**：填补了离散神经网络优化在非欧氏超立方体损失曲面平坦化上的理论空白，提升了极低比特模型的泛化鲁棒性。

### 10. 奖励基底分解：解构多用户偏好异质性与群体共识表征

**Reward Basis Decomposition for Interpreting Preference Heterogeneity**
热度未测得 ｜ 💻 [代码](https://github.com/RachelFreedman/RBD) ｜ [arXiv:2611.31640](https://arxiv.org/abs/2611.31640)

- **问题**：现有单一头奖励模型无法区分群体共有价值取向与个体特异偏好，难以定位对齐训练中偏好冲突的根源。
- **做法**：提出奖励基底分解（RBD），将每位用户的偏好权重正交拆解为群体共有方向与个体独立方向，结合稀疏自编码器进行解耦分析。
- **效果**：在合成数据集上成功复原人工埋藏的个体偏好；而在真实 PRISM 等多偏好数据集上发现单一群体共有方向已主导绝大部分有效表征。
- **值得看**：为揭示多偏好奖励模型深层表征结构提供了可量化工具，揭示了真实人类对齐数据中群体共识与个体差异的实际分布。

---

## 五、机器人与具身智能

### 1. Motion Mamba 2.0：长程人形机器人全身动作自回归扩散状态空间模型

**Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control**
Peking University ｜ 🔥 HF 232 赞 ｜ 💻 [代码](https://github.com/AIGeeksGroup/MotionMamba2.0) ｜ [arXiv:2611.29897](https://arxiv.org/abs/2611.29897)

- **问题**：人形机器人长时程多阶段全身动作生成中，传统自注意力窗口受限难以追溯远距离时序，重复去噪推理导致控制严重延迟。
- **做法**：提出 Motion Mamba 2.0，将局部注意力、可恢复 Mamba 循环状态与持久内容记忆深度融合，并结合 CUDA Graph 与算子融合全面优化推理。
- **效果**：在 RTX 4090 上实现 6.14 倍成倍加速（延迟降至 276ms），支持长达 39.5 秒的精准全身控制，并在宇树 Unitree G1 真机上实现键盘实时交互运控。
- **值得看**：斩获 232 个社区赞，是目前将 Mamba 状态空间模型高效落地于长时程双足人形机器人真机控制的最强开源系统。

### 2. WorldLeague：物理世界具身智能体多维度执行能力综合评测

**WorldLeague: Benchmarking Physical Agency**
National University of Singapore ｜ 🔥 HF 87 赞 ｜ 💻 [代码](https://github.com/xyangzhou/WorldLeague) ｜ [arXiv:2611.30989](https://arxiv.org/abs/2611.30989)

- **问题**：现有智能体常因评测仅考量离散问答而脱离物理现实，缺乏统一跨 VLM、VLA 和世界动作模型的物理目标达成度基准。
- **做法**：推出包含 60 项机器人任务的 WorldLeague，通过机器人实际轨迹量化交互进度与物理成功率，建立物理能力雷达画像。
- **效果**：评测 13 款前沿系统发现，即便 VLM 能在 71.8% 的情况下回答对最终场景问题，其实际物理交互得分依然为零；Claude Fable 5.2 综合得分最高。
- **值得看**：尖锐揭露了语言大模型“嘴上说得对、物理动不了”的认知与操作割裂，为物理具身系统构建了科学衡量标尺。

### 3. ACAP：面向高效机器人协同控制的异步代码智能体策略

**ACAP: Asynchronous Coding Agents for Efficient Robot Control**
MMLab@NTU ｜ 🔥 HF 68 赞 ｜ [arXiv:2611.31205](https://arxiv.org/abs/2611.31205)

- **问题**：单一代码智能体负责整个机器人的所有硬件时容易因复杂推理造成整体阻塞，导致原本可并行的肢体动作严重迟滞。
- **做法**：提出 ACAP，将机器人按硬件配置解耦为多个独立异步运作的局部智能体（如机械臂、底盘），由超级调度智能体协调依赖关系。
- **效果**：在真实世界的 25 项任务部署中，将任务平均耗时降低 28.2%，在双臂紧密协同与移动操作任务中均显著超越单智能体集中策略。
- **值得看**：将分布式微服务思想引入具身机器人控制架构，兼顾了独立部件并行吞吐与紧密交互协同的物理自洽。

### 4. nanoAstra：探索将多模态大模型训练为通用机器人操作基座模型

**A Glimpse of Training VLMs as Foundation Models for Robotic Manipulation**
Tsinghua University ｜ 🔥 HF 47 赞 ｜ 💻 [代码](https://github.com/Hugo-AGI/nanoAstra) ｜ [arXiv:2611.29338](https://arxiv.org/abs/2611.29338)

- **问题**：GPT-6 Astra 等前沿基座展现出强大的跨场景操作泛化，但因闭源难以复现其从通用 VLM 迁移到机器人策略的训练秘诀。
- **做法**：提出 nanoAstra，引入动作语义结构化建模与能力保全监督微调（CP-SFT），通过专属系统提示将操作约束在标准化空间，混合 5000 小时真实操作数据预训练。
- **效果**：9B 模型在 RoboTwin 2.0 随机基准上达成 17.8% 零样本成功率，大幅超越同等规模 VLA 与 WAM；单张 H20 上推理速度超越物理动作执行。
- **值得看**：清晰解密了通用多模态大模型向具身操作微调的损失设计与动作空间离散化配方，提供了开源可复现的完整范本。

### 5. Innata-0：模型与智能体协同设计的原生具身世界系统

**Innata-0: A Native Embodied World System with Model-Agent Co-Design**
Beijing Academy of Artificial Intelligence ｜ 🔥 HF 45 赞 ｜ [arXiv:2611.30254](https://arxiv.org/abs/2611.30254)

- **问题**：独立世界动作模型在长程物理交互中容易因多步误差累积导致控制崩溃，而外挂式智能体又缺乏对物理底层动力学的连续感知。
- **做法**：推出 Innata-0 系统，采用三塔 Transformer 架构融合理解、预测与动作，搭配具备状态验证与自我恢复能力的智能体形成闭环协同设计。
- **效果**：在物理环境的长程操作、世界动态因果推演与意外故障自愈测试中均表现出极强的鲁棒性，多任务成功率显著超越分离式管线。
- **值得看**：智源研究院在物理具身智能系统层面的重要探索，展示了原生世界动作模型与长程调度智能体从底层共同训练的威力。

### 6. PyRUA-Dex：利用代码智能体自主学习双手机械臂灵巧双手操作策略

**PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents**
DAGroup-PKU ｜ 🔥 HF 44 赞 ｜ [arXiv:2611.33144](https://arxiv.org/abs/2611.33144)

- **问题**：双手灵巧操作高度依赖高难度微细接触控制，但高质量遥操作演示数据采集极其昂贵且无法提供触觉力反馈。
- **做法**：提出完全免人类示教的 PyRUA-Dex，由多个代码智能体在仿真中并行探索技能并蒸馏为紧凑可执行程序，在随机化布局中自适应迭代。
- **效果**：在 Bench2Dex 上取得 72.9 分，全随机 DexJoCo 上成功率达 81.0%；并在两台 22-DoF 机械手真机上仅耗时 30 分钟即根据乐谱学会钢琴弹奏与毛笔书法。
- **值得看**：彻底颠覆了传统的模仿学习与示教采集瓶颈，用自主编写的高级控制程序完成了极其精巧的高自由度双手操作。

### 7. Entangle：基于人类示范视频上下文学习的跨任务世界动作模型

**Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts**
🔥 HF 35 赞 ｜ [arXiv:2611.28732](https://arxiv.org/abs/2611.28732)

- **问题**：机器人看人类视频学习新任务时，缺乏动作层面的时间精细对齐，容易走“抄捷径”依赖初始场景而忽视上下文动作指引。
- **做法**：提出 Entangle，通过视-视生成扩充与机器人轨迹时间精确对齐的人类视频，并在训练中引入任务内对比目标，强迫模型追踪动作本质。
- **效果**：无需任何目标任务微调，在 Astribot S1 机器人上 6 项未见任务平均得分 83.5/100，在 RoboTwin 上超越 Zero-WAM 达 22.6 个百分点。
- **值得看**：实现了只看一段单目人类生活视频即在真实人形机械臂上即插即用迁移操作，具备极强的工具替换与场景分布外泛化力。

### 8. 具身智能折戟“镜像测试”：反射镜面如何击溃前沿机器人控制策略

**Embodied AI Fails the Mirror Test: How a Simple Mirror Breaks Robot Policies**
intelligence++ ｜ 🔥 HF 34 赞 ｜ 💻 [代码](https://github.com/iPPLab/robodojo-mirror) ｜ [arXiv:2611.33010](https://arxiv.org/abs/2611.33010)

- **问题**：人形机器人和机械臂进入家庭与实验室后将不可避免地面对镜面、玻璃与高光反射，这类环境对当前策略的扰动此前未被系统评估。
- **做法**：提出 RoboDojo-Mirror 评测基准，对比无镜面、单面镜、双面镜和镜面桌面环境下 5 款主流 VLA 与世界模型的动作稳定性。
- **效果**：所有反射条件均导致策略性能腰斩，镜面桌面上成功率降幅高达 62.5 个百分点；分析显示 50-88% 的失败由模型抓取虚假倒影引发。
- **值得看**：生动模拟生物学镜像自我认知测试，精准击中当前主流具身视觉策略将“虚像”误判为物理实体的空间感知死穴。

### 9. 原生隐式动作模型：从视频世界模型中自监督提取通用动态控制

**World Models as Native Latent Action Models**
SenseTime ｜ 🔥 HF 31 赞 ｜ [arXiv:2611.30898](https://arxiv.org/abs/2611.30898)

- **问题**：海量无动作标注的人类视频与跨机构异构机器人视频难以直接训练统一策略，从头训练隐式动作模型又极易造成动态表征失真。
- **做法**：提出原生 LAM 与 PAWlicy 预训练范式，直接在冻结视频扩散模型内部引入可学习动态寄存器充当因果桥梁，从视频纯动态反推控制。
- **效果**：在 3.8B 模型上使 RoboTwin 2.0 随机域策略成功率达到 93.6%，刷新 VLA 记录，并在实体真机上显著超越 pi_0.5 基础策略。
- **值得看**：巧妙将预训练视频世界模型作为“动态教师”，无缝打通跨实体机械臂、跨人类手势到机器人控制的通用动作空间。

### 10. RUIBench：解构机器人接口设计对具身智能体执行可靠性的决定性影响

**RUIBench: What Makes a Good Robot-Use Interface?**
Show Lab ｜ 🔥 HF 22 赞 ｜ 💻 [代码](https://github.com/showlab/RUIBench) ｜ [arXiv:2611.31115](https://arxiv.org/abs/2611.31115)

- **问题**：智能体在具身场景下的推理往往因底层机器人控制接口设计不良而受阻，但学术界此前极少将接口本身作为变量系统实验。
- **做法**：推出包含 30 项操作任务的 RUIBench 与跨 6 种动作抽象的 RUIKit，评估不同粒度动作调用对大模型策略成败的直接影响。
- **效果**：仅改变机器人软件接口，前沿智能体的任务成功率便从 45% 剧增至 81%，4B 微调模型的成功率更是从 13% 跃升至 47%。
- **值得看**：首次定量证明了良好抽象的接口设计能够抹平大模型算力差距，为具身系统软硬件协同协议标准化敲响了警钟。

---

## 六、智能眼镜 / 可穿戴 / 第一人称视觉

> 本周智能眼镜与可穿戴 XR 方向公开社区热度总体较为平稳（仅两篇具备公开点赞信号），反映出端侧可穿戴与第一人称感知领域公开开源成果依然偏少；但从论文技术深度来看，研究界正扎实推进智能眼镜在无原生截屏下的真实 GUI 定位、微型脑电及肌电多模态融合、以及毫米级绝对深度恢复等关键工程瓶颈。

### 1. EgoUseBench：第一人称动态环境下智能眼镜计算机使用智能体基准

**EgoUseBench: Benchmarking Computer-Use Agents under Evolving First-Person Contexts**
Zhejiang University ｜ 🔥 HF 20 赞 ｜ 💻 [代码](https://github.com/YurunChen/EgoUseBench) ｜ [arXiv:2611.34466](https://arxiv.org/abs/2611.34466)

- **问题**：智能眼镜等可穿戴设备让智能体能同时感知物理环境与数字屏幕，但在用户视线动态变化时，智能体如何保持对数字任务意图的自洽跟踪仍无评估。
- **做法**：基于 74 小时第一人称视频构建包含 693 项任务的 EgoUseBench，涵盖用户需求修正、环境刷新与主动澄清三类动态演化场景。
- **效果**：评测发现前沿多模态模型在线第一人称执行成功率较传统静态截屏大幅下降 26.3%，暴露出物理意图流变时的灾难性脱节。
- **值得看**：将 CUA 的评测边界从孤立屏幕推向真实佩戴第一人称日常场景，为下一代端侧智能眼镜助手树立了关键评估标杆。

### 2. ViDiHand2：结合视频扩散先验与几何约束的野外三维手部动作重建

**ViDiHand2: Unifying Video Diffusion Priors and Hand Geometry for 3D Hand Motion Reconstruction in the Wild**
ACE Robotics ｜ 🔥 HF 19 赞 ｜ 💻 [代码](https://github.com/NTUYWANG103/ViDiHand) ｜ [arXiv:2611.30597](https://arxiv.org/abs/2611.30597)

- **问题**：从头戴设备视频中重建三维手势是 XR 交互的核心，但纯外观深度回归在面对未见相机外参和遮挡时误差极大且缺乏泛化性。
- **做法**：提出 ViDiHand2，将直接深度回归重塑为细粒度几何约束求解，结合 MANO 手部度量结构与视频扩散先验，利用置信门控融合自适应纠偏。
- **效果**：在 7 个公开基准上全线超越 18 种对比基线，在野外场景中将绝对关节点误差降低 42%，检测失败率缩减 8.8 倍，并以 57 FPS 实时运行。
- **值得看**：巧妙融合了扩散模型的语义补全能力与刚性人体手部几何约束，满足了头显和智能眼镜低延迟高保真交互需求。

### 3. GlassGround：超越原生截屏的智能眼镜第一人称界面元素定位基准

**GlassGround: GUI Grounding Beyond Native Screenshots with Egocentric Wearable Vision**
热度未测得 ｜ 💻 [代码](https://github.com/yunnw/GlassGround) ｜ [arXiv:2611.33760](https://arxiv.org/abs/2611.33760)

- **问题**：佩戴智能眼镜时无法直接获取手机或电脑的内部原生截屏，必须从头戴摄像头拍摄的畸变、反光且带手势遮挡的画面中定位界面图标。
- **做法**：推出首个跨 Android 与 iOS 的智能眼镜界面定位基准 GlassGround，采集 4 款代表性可穿戴设备在 4 种实际光照角度下的 3,250 个真实用例。
- **效果**：十款主流开源模型在真实眼镜视角下的定位准确率大幅跌落，即便结合专门的透视矫正，性能仍远低于原生截屏下的水准。
- **值得看**：直面智能眼镜作为物理伴随设备时最核心的“所见即所点”交互难题，揭示了视盘倾斜与镜面反光带来的感知鸿沟。

### 4. EgoMyo：融合第一人称视频与肌电手环的物理手部接触力估算

**EgoMyo: Physical Hand State Estimation from Egocentric Video and Wrist Electromyography**
热度未测得 ｜ [arXiv:2611.34224](https://arxiv.org/abs/2611.34224)

- **问题**：纯视觉穿戴相机易受手部遮挡影响，且单凭图像无法感知手指施加的实际物理接触力与微细肌肉激活状态。
- **做法**：推出 EgoMyo 基准与 MyoBridge 架构，将第一人称视频与腕部表面肌电（sEMG）传感器对齐融合，由手部语义区域动态门控分配肌电特征。
- **效果**：在 50 名佩戴者 575 万帧真实数据上，将手势姿态误差降低 39.8%，接触力估算误差降低 18.5%，在未见个体上表现出强劲泛化。
- **值得看**：为可穿戴智能手环与 AR 眼镜的跨模态互补融合提供了坚实的数据集与分层注意力网络范式。

### 5. 穿戴相机何时录制：基于持续脑电工作记忆状态的按需捕获策略

**When Should a Wearable Camera Record? EEG-Guided Context Capture Driven by a Sustained Brain State**
热度未测得 ｜ [arXiv:2611.36522](https://arxiv.org/abs/2611.36522)

- **问题**：智能眼镜全天候连续录像不仅消耗海量电量与存储，更会带来极其严重的隐私担忧与海量冗余日常废片。
- **做法**：探索利用轻量脑电（EEG）信号中反映工作记忆负荷的脑状态作为触发阈值，通过时序指数平滑自适应请求关键事件录制窗口。
- **效果**：在保留 100% 关键工作记忆任务片段的前提下使相机录制时长减少 23%，并评估了 8 电极镜框电极排布对突发注意力捕获的有效性。
- **值得看**：探索了脑机感知与可穿戴眼镜深度整合的前沿方向，为兼顾端侧低功耗与隐私保护的智能触发策略开辟了新途径。

### 6. MidasTUI：利用日常物品为头戴显示设备即时构建实体交互界面

**MidasTUI: Instant Tangible User Interfaces for Wearable Displays using Everyday Objects**
热度未测得 ｜ [arXiv:2611.34945](https://arxiv.org/abs/2611.34945)

- **问题**：智能眼镜在空中的手势交互容易诱发手臂酸痛（大猩猩臂效应）且缺乏实体触觉阻尼，而专用手柄又极为笨重不便随身携带。
- **做法**：提出 MidasTUI 系统，利用头显摄像头与时序分类器识别手持任意常见物品（如耳机盒、水杯）的微小滑移，即时映射为虚拟滑块或鼠标。
- **效果**：用户研究表明，将输入映射到桌面日常物品大幅减轻了肌肉疲劳，在操作精度、主观易用性与控制感上均显著优于纯空中悬空手势。
- **值得看**：以极低成本将日常生活物理空间实体化为 XR 虚拟工作台，展示了人机交互在穿戴泛在计算中的巧妙巧思。

### 7. MemHand：基于时序增强记忆的第一人称世界坐标手部动作重建

**MemHand: Memory-Enhanced World-Space Hand Motion Reconstruction from Egocentric Videos**
热度未测得 ｜ [arXiv:2611.32876](https://arxiv.org/abs/2611.32876)

- **问题**：头戴设备视角下双手经常移出画面边缘或发生剧烈自遮挡，单帧重建难以维持世界坐标系下轨迹的绝对时空连续性。
- **做法**：提出 MemHand，构建具备长短程记忆插值特性的时序循环框架，利用身体动力学惯性补偿视场外短暂丢失的手势状态。
- **效果**：显著改善了双手交互过程中的抖动与出画跳变，在世界坐标系下重建轨迹平滑度与绝对误差指标均超越前序基线。
- **值得看**：彻底解决了 XR 第一人称录像中双手因视场角有限进出画面造成的位姿崩溃，为离线具身动作迁移打牢基础。

### 8. PAVE：面向视障辅助偏好对齐的第一人称视觉环境问答框架

**PAVE: Preference-Aligned Visual Egocentric Learning for the Blind and Low-Vision Users**
热度未测得 ｜ 💻 [代码](https://github.com/shawnliang420/PAVE) ｜ [arXiv:2611.32996](https://arxiv.org/abs/2611.32996)

- **问题**：视障群体佩戴智能眼镜问答时，传统模型仅追求事实正确，常输出冗长、缺乏空间朝向指导且缺乏可操作性的无用回答。
- **做法**：构建符合真实视障沟通准则的 PA-EgoQA 数据集，提出 PAVE 框架与 Filter-GRPO 强化对齐算法，按问题意图动态优化空间导向与简明度。
- **效果**：在三大多模态基座上均取得事实正确性与辅助实用性的同步提升，有效抑制冗长废话并精确提供避障与方角描述。
- **值得看**：将强化对齐技术与特殊人群可穿戴辅助真实需求深度结合，展示了多模态智能体在社会公益无障碍领域的落地价值。

### 9. EgoCARBS：第一人称视频遇上主动超声声学感知的厨房动作理解

**EgoCARBS: Egocentric Video Meets Active Acoustics for Kitchen Action Understanding**
热度未测得 ｜ [arXiv:2611.33565](https://arxiv.org/abs/2611.33565)

- **问题**：第一人称头戴摄像头极易漏拍视场外的下垂手臂和桌面下动作，安装固定全局视角摄像头在隐私与安装场景上严重受限。
- **做法**：推出 EgoCARBS 基准，让智能眼镜与智能手表发射人耳听不见的高频超声脉冲，利用微型麦克风捕获肢体回声，结合手部动作协同建模。
- **效果**：在 11.4 小时真实厨房日常动作中，主动声学感知在视线丢失双手时提供了关键动作补偿，动词识别准确率超越固定第三人称监控。
- **值得看**：展现了智能手表与智能眼镜“声学+视觉”多穿戴协同感知盲区的巨大威力，打破了单目穿戴相机的视场角物理瓶颈。

### 10. EgoDepth-Bench：面向第一人称操作的毫米级绝对度量深度基准

**EgoDepth-Bench: Benchmarking Metric Depth for Egocentric Manipulation**
热度未测得 ｜ [arXiv:2611.30734](https://arxiv.org/abs/2611.30734)

- **问题**：智能眼镜与头戴设备进行手眼操作需要精准的绝对物理距离，现有基准多为相对深度，无法支持精准抓握。
- **做法**：构建覆盖 37 个物理场景、超 94 万样本的 EgoDepth-Bench，利用 5 组主动红外立体视觉传感器获取原生鱼眼视角下的高精绝对深度真值。
- **效果**：在完全未见场景中，基于此基准微调的深度模型使绝对相对误差从 0.708 剧降至 0.091，手部与物体边缘深度覆盖率大幅提升。
- **值得看**：为第一人称 XR 虚拟物体贴合及近场手部交互提供了极其罕见的高精度绝对度量基准与真值数据源。
