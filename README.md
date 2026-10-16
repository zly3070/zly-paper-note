如果说时序狭义上来说就是足够长的因推导出一定的果
那么可不可以采用 BERT 风格的训练，把时序里的某些词随机遮住（换成 [MASK]），让模型去猜。
不过，反向的时候能否理解？

反向推理时可不可以有种扩散的感觉

把坐标离散化成网络，让训练数据和预测变得不那么稀疏，更接近语言任务，然后使用类似scheduled sampling的思路来改进；网格化是没关系的，因为本身eye fixation就类似一个大网格，后面知道了这个叫软注意力，这使得其可导

### Predicting Human Scanpaths in Visual Question Answering，CVPR 2021
完整读完文章，感觉相当不错，哈哈有点初入门道了呀
1. 替换 Conv-LSTM
2. 为 VQAModel 增加 Reasoning 头

** 但是至今也还是没进入文本和图表回看的步骤，这应该会是将来的方向 **

### 我再思考了一下，好像目前纠结于这个什么什么模型架构没啥用，到头了已经，再多也是修修补补。我要把更多的注意力集中到不同模态间的回看，要证明这种拟人的阅读理解方法有利于模型读图

如果简单来说，可以看成是输入时候多模态的混合、reasoning 时怎样组织多模态的信息

## 未来要读-关于多模态的回看，机器阅读理解新方式

### Hierarchical Question-Image Co-Attention for Visual Question Answering，NeurIPS 2016

### Compositional Attention Networks for Machine Reasoning，MAC，ICLR 2018

### Chartist: Task-driven Eye Movement Control for Chart Reading，CHI 2025

### ChartGaze: Enhancing Chart Understanding in LVLMs with Eye-Tracking Guided Attention Refinement，EMNLP 2025

### ReFocus: Visual Editing as a Chain of Thought for Structured Image Understanding，ICML 2025

### Qwen Look Again: Guiding Vision-Language Reasoning Models to Re-attention Visual Information，2025

/*

### Multimodal Data Comprehension: Understanding How Visual-Textual Chains of Information Influence Data Interpretation, IEEE 2026 **best paper**

先可视化链促进了假设驱动的探索性理解 ，而文本优先链则产生类似于框架效应的确认性理解 ，其中可视化用来强化和确认文本中得出的观察。

### Contrastive Language-Image Pretrained Models are Zero-Shot Human Scanpath Predictors，IEEE 2026

零样本的Clip，被直接用在眼动路径预测上，不可思议

人类眼动的关注点，最初受自下而上的视觉特征影响，随后受自上而下的任务分化

这么说使用DINO的性能极好的视觉特征解码器，再搭配NeVa用于自上而下生成视觉扫描路径，说不定有很好的效果

### Gaze Scanpath Transformer: Predicting Visual Search Target by Spatiotemporal Semantic Modeling of Gaze Scanpath，IEEE 2024

### Scanpath Prediction via Utilizing Peripheral Information of the Human Visual System，ICME 2025

### Few-shot Personalized Scanpath Prediction，CVPR 2025

*/
