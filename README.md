如果说时序狭义上来说就是足够长的因推导出一定的果
那么可不可以采用 BERT 风格的训练，把时序里的某些词随机遮住（换成 [MASK]），让模型去猜。
不过，反向的时候能否理解？

反向推理时可不可以有种扩散的感觉

把坐标离散化成网络，让训练数据和预测变得不那么稀疏，更接近语言任务，然后使用类似scheduled sampling的思路来改进；网格化是没关系的，因为本身eye fixation就类似一个大网格，后面知道了这个叫软注意力，这使得其可导

### Predicting Human Scanpaths in Visual Question Answering，CVPR 2021
完整读完文章，感觉相当不错，哈哈有点初入门道了呀
1. 替换 Conv-LSTM
2. 为 VQAModel 增加 Reasoning 头

**但是至今也还是没进入文本和图表回看的步骤，这应该会是将来的方向**

### 我再思考了一下，好像目前纠结于这个什么什么模型架构没啥用，到头了已经，再多也是修修补补。我要把更多的注意力集中到不同模态间的回看，要证明这种拟人的阅读理解方法有利于模型读图

如果简单来说，可以看成是输入时候多模态的混合、reasoning 时怎样组织多模态的信息

## 未来要读-关于多模态的回看，机器阅读理解新方式

Hierarchical Question-Image Co-Attention for Visual Question Answering，NeurIPS 2016

一个很标准的协同注意力架构，在不同模态中融合了互相的信息

word-level -> phrase-level -> question-level; 在不同的层次下和图表做co-attention，效果显著的好！

t 长的每个 token 与其后 s:1~3 长度的token做一维卷积，经过 max-pooling，即提取反应最强烈的词组词义，再送入 LSTM，输出 t 长的上下文特征，q_ts 表示问题（q）在第 t 个时间步（t）上的句子级（s）特征

关于交叉注意力的范式是极好的，平行注意力还是交替注意力？谁知道呢？

交替注意力大概是最早实现多模态间回看的架构，但是硬性要求了跨模态交互的顺序，没能达到自适应，或许我可以自己跑下来判断模型是否有交替地理解起来。

Compositional Attention Networks for Machine Reasoning，MAC，ICLR 2018

**MAC** 单元被设计成是捕捉一个基础但通用的推理步骤的内部运作，单元将内存与控制分离

<img width="1337" height="989" alt="mac" src="https://github.com/user-attachments/assets/2edbc149-43b2-4b4d-929b-ede9fc98b783" />

给定一个知识库 K（VQA 中是一张图片）和一个任务描述 q（VQA 中是问题），模型会推断出分解为一系列推理操作 p ，这些操作与知识库交互，通过迭代聚合和操作信息来完成当前任务。

词嵌入进入 biLSTM（双向长短期记忆网络）， 拼成 2d 的 q = [cw1, cws]，代表一整句话的问题表示。

之后对于每一步 i = 1,...,p，问题 q 通过一个线性变化转换为每一步对应的问题表示 qi。

𝒒𝒊 = Wi_d×2d * ​q+bi_d

对于图像，先进入冻结的 ResNet101，提取中间层 conv4，再经过两层简单的 CNN 压缩成 d 维，获得最终图像表示---知识库 K^H*W*d = {k^d_h,w | h,w=1,1 -> H,W }

<img width="2042" height="677" alt="cuh" src="https://github.com/user-attachments/assets/b6df627c-1456-46ad-84f0-0311696d3b90" />

控制单元输出 ci -- 该时刻专注的词，（软关注，加权），放在今天即是需要寻找的目标在问题文本中的体现--一个查询

之后的结构大差不差了，但其实设计的细节还是有的，这里篇幅限制，不再赘述

值得注意的是，可能是年代比较久远了，原文中也说对于有一系列固定答案集合的 CLEVR 数据集（封闭集合），输出单元只是分类器，无法应对开放答案。
 
Chartist: Task-driven Eye Movement Control for Chart Reading，CHI 2025

这个很像啊很像（具体指的是什么我已经忘记了。。。），这个工作提出了由显著的视觉刺激如高对比度颜色驱动的自下而上注意力（free-viewing）和由上层思维理解任务所驱动的自上而下注意力(task-driven)。目前大多数模型集中在前者，与 free-viewing 相比，task-driven 在同一个理解任务上的 scanpath 更加连贯，在不同任务间差异很大。Temporal information 时序信息 and individual-specific behaviors 个体特定行为 are still missing from task-driven-saliency maps. 

<img width="500" height="319" alt="chi25-46-fig1" src="https://github.com/user-attachments/assets/b613cc09-f5b3-4c51-856a-6105012a7bdf" />

**also tackling the limitations of human cognition in chart question answering** 这句话很有意思，模型要预测人的扫描路径，就必须把“人会受这些认知限制（工作记忆有限、注意力有限、感知偏差、推理负荷、先验知识影响）影响”这件事建模进去。

眼动的基本原理基本就是--模型根据观察存储在内存中的图表获得的信息，对下一个子任务做出决策，每个子任务控制像素级的眼球运动，并从凝视的中央视野区域获取信息。

**we propose a hierarchical control architecture for modeling** ,又是这个！它体现了人类如何将复杂任务拆分成更易解决的子任务。机器学习社区在各类运动控制领域实现层级架构方面的前景性进展显示了其在眼动控制方面的潜力。This particular hierarchical architecture is composed of a high-level cognitive controller for deciding subtasks and a low-level oculomotor controller for moving the gaze. The cognitive controller is powered by large language models (LLMs) [1] for understanding the task, analyzing the information obtained, and selecting operations for collecting information from the chart. In the oculomotor control, the approach employs deep reinforcement learning (RL) [59], training RL agents for each operation to perform detail-level gaze movements.

工作流程大概就是搜索文本标签，寻找图形标记，读取相关值，当内存中的信息足以应对任务时，凝视运动可以停止，给出答案。

这篇我有点没看明白，仿佛是越贴近现代的论文，就越会隐藏其模型在架构上的实现细节。

ChartGaze: Enhancing Chart Understanding in LVLMs with Eye-Tracking Guided Attention Refinement，EMNLP 2025

none...

### 这里非常有问题，体现出模型并没有学会 order，只是在做对现有数据的拟合

<img width="624" height="209" alt="img_v3_02173_e9845de1-d535-42bd-ab2d-fe98beff137g" src="https://github.com/user-attachments/assets/15a1a473-d916-46b4-bcac-90143a4d3723" />

### 面对这个，我完全没有办法，不知道怎么继续做

ReFocus: Visual Editing as a Chain of Thought for Structured Image Understanding，ICML 2025

好吧  这篇文章我还是被他的名字欺骗了，就是增强了相关区域的自下而上的显著性，没有在时序上有任何工作
我觉得这种显著应该自然发生在模型的内部，但是很奇怪却没有

Qwen Look Again: Guiding Vision-Language Reasoning Models to Re-attention Visual Information，2025

得好好看看这篇，或说我已经好久没有看到有启发性的文章了，不过本身读的也比较少。

#### 所以我觉得如果能自行地补充视觉 token 的浓度，那应该都行的吧。。。

最近的研究都通过一些方法来调整视觉token的权重，但大多数他们只是人工决定了何时引入，（确实，之前的有些研究是这样子的）。这里可以让模型自发决定何时重新访问视觉信息，无需依赖人类的先验知识。

studies show that the hallucinations in VLMs are related to the language priors accumulated during the VLM's generation process. 研究发现，VLM的幻觉来自其在生成过程中产生的语言先验。

Caption Hallucination Assessment with Image Relevance **CHAIR** 图像相关性描述幻觉评估

Hallucination in VLMs 来源于推理过程中，文本相关的内容逐渐稀释了视觉内容，导致了语法上连贯但是视觉上不切实际的内容。这种问题在 VLRMs 即视觉语言推理模型中显得更加突出、显著。直观的想法是利用文本提示词比如 “Look at the image agein” 来迫使模型去回想和抑制幻觉。

<img width="404" height="235" alt="image" src="https://github.com/user-attachments/assets/c7724d01-3eb2-4025-aef7-01c5e6ca1a33" />

但是可以看到 with text-only reflection 的幻觉并没有减轻，之后论文中的图片还继续研究了视觉 token 的平均权重会随着推理过程减少，即使有显示地指明模型输出回想步骤也没有帮助提升视觉权重的占比。

所以提出使用强化学习的 Qwen-LookAgain 来减轻幻觉和提升正确率。强化学习指导模型自发地inrush视觉-文本的回想过程，强迫它重聚注意力到视觉信息来纠正推理中的错误。

首先使用了 BRPO，一种基于规则的强化学习方法来训练 Qwen2.5-VL-7B-Instruct 生成 n 步的反思 on its own，得到 Qwen-Zero。值得注意的是，Zero 会自发地生成多个不同角度的多步反思，随着训练迭代，这些反思会变得更加简洁。Qwen-Zero被用于构建Qwen-Zero-40k这个模型，一个有反思的推理数据集，which undergoes human verification and correction.然后证实了随着 token 生成，VLM 对于视觉信息的注意力会下降。接着证明了在模型生成过程中增强视觉信息会增强对于视觉信息的注意力。（这可以很好验证上一篇文章中对于视觉区域做的处理很好的增强了正确率）接着对于 Qwen2.5-VL-7B-Instruct 并行地用两种方法，VTC 和 VTR，当 start with <REFLECTION> ，VTC 只是简单地 copy 了完整的输入图片的视觉 token 到反思的开头阶段。而 VTR 则根据上下文注意力分布，将那些具有较高注意力权重的视觉标记引导到反思过程的开始阶段。

<img width="1375" height="615" alt="qwen_la" src="https://github.com/user-attachments/assets/a4ce4c2e-a7ac-45b5-8d8e-089320146f0c" />

这张图很有效的展示了其工作流，正是如此！无论是 VTC 还是 VTR 都引入了图片 token 和 反思流程，这篇论文总体上说就看到这了。

### 接下去我好好看看 IEEE VR 的前沿工作在干嘛

#### 希望研究人怎样更自然地进入并控制虚拟世界 可以把长期目标总结成这个

High-resolution image reconstruction with latent diffusion models from human brain activity，2023 IEEE CVPR

这个颇有意思呀，我觉得只要能把这个过程做精准了，那么把他反向过来就有可能在人脑中复现图片。

其两位作者的相关工作也可以看一下。

<img width="550" height="173" alt="image" src="https://github.com/user-attachments/assets/875b641c-b407-47e0-89ae-ac2d0acf4ec3" />

- Presented images (red box, top row) and images reconstructed from fMRI signals (gray box, bottom row) for one subject (subj01).

we attempt to tackle the above challenges by re-constructing visual images from fMRI signals using an LDM named Stable Diffusion.

我们尝试使用名为稳定扩散的潜在扩散模型（LDM）从 fMRI 信号中重建视觉图像。该框架基于大型数据集进行训练，具有高水平的文本转图像的生成性能。 我们的简单框架能够在无需对复杂深度学习模型进行训练或微调的情况下，以 high semantic fidelity 来重建高分辨率图像。我们还对 LDM 的每个组成部分提供生物性上的可解释性，包括正向/反向扩散过程、U-Net 以及具有不同噪声水平的潜在表征。

重要的是，我们从神经科学视角对 LDM 的每个组成部分进行定量解释，通过将特定组成部分映射到不同的脑区。

哦  所以这个研究的突破性就在于使用了扩散模型来做这个工作

与受生物启发的架构如 CNN 相比，DM 与大脑之间的对应关系不那么明显

fMRI经过训练的线性模型得到预测的z向量，这是fMRI的潜在表征图像，再经过一个D（图像解码器）得到粗糙的Xz粗糙的重建图像。Xz经过调整尺寸再送入ϵ图像编码器，经过DP（Diffusion Process扩散加噪过程），形成Zt，再以c（更高视觉皮层的text information）为条件的U-Net迭代好几步去噪，得到Zc（结合了语义条件去噪后的潜在表示。），再经过D解码得到Xzc。**如下图所示**

<img width="348" height="550" alt="10205187-fig-2-source-small" src="https://github.com/user-attachments/assets/1658d0d1-c78a-4fe5-9c1d-e651bf210cbf" />

U-Net用反卷积组合特征的排列方式以分类图像。

LDM先训练自编码器，在隐藏控件中迭代去噪，省算力。

我们方法中唯一需要训练的是构建线性模型，将 fMRI 信号映射到每个 LDM 组件，无需对深度学习模型进行训练或微调。

为了深入了解去噪过程，在Zc降噪的早期，中期和后期提取了去噪过程，并将他们独特的差异映射到大脑皮层上。

如果将场景世界视为一种可拟合的多维形态，那么可以尝试让模型去拟合这个世界。而非是本质上的分类器。

<img width="526" height="550" alt="10205187-fig-3-source-small" src="https://github.com/user-attachments/assets/75a2c8b1-dc15-468f-8bfe-e788a117b1cf" />

做了一组测试，检测由z，c和Zc重建得到的图像。这是同一个受试者的视觉重建结果

对重建图像具体细节的分歧可能源于受试者间感知体验的不同，而非重建失败。受试者在每个图片上的重建也体现出一定的相关性和趋同性。

<img width="550" height="462" alt="10205187-fig-4-source-small" src="https://github.com/user-attachments/assets/12328695-72f2-4cda-93a5-f2ee9608a110" />

### _[Click here](./vision-reconstruction-from-brain-activity.md) to view the reconstruction work and more details._ ###

EYELIGNR:AligningGazeandTextviaContrastiveLearningforImprovedReadingScanpathPrediction，2026

Reading information graphics: The role of spatial contiguity and dual attentional guidance，2009：

通过眼动研究文字与图形的布局、阅读引导如何影响信息整合。它提示你，图文距离、对应关系、阅读顺序都可以成为实验变量。

Gaze-Driven Adaptive Interventions for Magazine-Style Narrative Visualizations，2019：当读者读到某句话时，动态高亮图表里的相关数据。对可视化素养较低的人群，干预改善了表现。它提示一个很合适的建模单位：原文中的句子或短语 ↔ 图表中的证据区域。

另外，截至这次检索，2026 年还有两个需要跟进的近邻预印本：GazeVLM 研究通过显式注视动作控制模型内部视觉关注；EviViT 利用人类搜索过程，在冻结基础模型的情况下学习去哪里获取细节。注意，前者的训练轨迹包含教师模型生成的数据，后者的人类搜索记录主要是鼠标、缩放等交互，都不能直接称为真实眼动。

**summury** ：在相同计算预算下，根据视觉证据自适应回读原文，能否比只回看图片、简单重复问题和固定图文交替，更有效地改善理解与纠错？

所以目标应当是设定一个回看指标？还是做修改？加模块减模块这种？

在 VLM 这种场景中，动作的同时去思考，回看？

感觉有点走错方向，如果机器能把 reasoning 的步骤做好，那就可以自然的产生合适需要回看需要加深确认的路径，没有必要显示的指明此时正在干什么?

 <!--
 ### Contrastive Language-Image Pretrained Models are Zero-Shot Human Scanpath Predictors，IEEE 2026

零样本的Clip，被直接用在眼动路径预测上，不可思议

人类眼动的关注点，最初受自下而上的视觉特征影响，随后受自上而下的任务分化

这么说使用DINO的性能极好的视觉特征解码器，再搭配NeVa用于自上而下生成视觉扫描路径，说不定有很好的效果

### Gaze Scanpath Transformer: Predicting Visual Search Target by Spatiotemporal Semantic Modeling of Gaze Scanpath，IEEE 2024

### Scanpath Prediction via Utilizing Peripheral Information of the Human Visual System，ICME 2025

### Few-shot Personalized Scanpath Prediction，CVPR 2025

 视觉神经解码、fMRI 重建视觉、BCI 视觉皮层刺激---如果能通过 fMRI 来重建视觉，一定也能通过读取信号来还原出脑内读到的东西，这样子就有可能。反向的过程或许可以通过经颅聚焦超声（tFUS）

 校准 retinotopic 地图
  → 图像经前端模型转成皮层激活图
  → 激活图经逆映射落到电极
  → 每个电极经校准模型转成刺激参数
  → 实时输出到高密度电极阵列
  → 多区域协同（V1/V4/V5）写入特征流

-->

### Multimodal Data Comprehension: Understanding How Visual-Textual Chains of Information Influence Data Interpretation, IEEE 2026 **best paper**

先可视化链促进了假设驱动的探索性理解 ，而文本优先链则产生类似于框架效应的确认性理解 ，其中可视化用来强化和确认文本中得出的观察。

