## TODO：使用 MindEye 公开的 subj01 权重，复现了 BrainCognizer 沿用的低层重建流程


## Visual Image Reconstruction from Human Brain Activity using a Combination of Multiscale Local Image Decoders, Neuron 2008

https://www.cell.com/AJHG/fulltext/S0896-6273(08)00958-6

combining local image bases of multiple scales, whose contrasts were independently decoded from fMRI activity by automatically selecting relevant voxels and exploiting their correlated patterns. 

视网膜拓扑图（Retinotopic map）是指在视觉系统中，视觉刺激在视网膜上的空间分布通过神经元网络在中枢神经系统中保持的拓扑映射。

拓扑即保持顺序性的意思。

一种可能的方法是利用早期视觉皮层中的视网膜定位。视网膜拓扑将特定视野位置与活动皮层位置或体素关联起来，从而从视野映射到皮层体素。

也有可能是多体素模式，视觉图像被认为在视觉皮层的多个空间尺度上表现。

It may be possible to extract multiscale information from fMRI signals and use it to achieve better reconstruction.

<img width="692" height="694" alt="gr1" src="https://github.com/user-attachments/assets/8417be68-f981-4aa4-86e3-cb6fa36c0b6f" />

̂𝐼(𝑥|𝐫) = ∑_m * 𝜆𝑚⁢ * 𝐶𝑚⁡(𝐫) * ⁢𝜙𝑚⁡(𝑥)

多体素解码器体现出了更高的性能，也说明了在早期视觉皮层，视野位置与皮层位置确实有相当规则的对应。

<img width="2641" height="2245" alt="image" src="https://github.com/user-attachments/assets/861235e7-4885-4cf0-85af-67e5301fb805" />

我发现在视野中央有视觉显著性的图像重建效果明显更好，这或许和眼动有关，值得考察一下。

## Visual Image Reconstruction from Brain Activity via Latent Representation, Annual Review of Vision Science 11 2025

Visual image reconstruction, the decoding of perceptual content from brain activity into images, has advanced significantly with the integration of deep neural networks (DNNs) and generative models. This review traces the field's evolution from early classification approaches to sophisticated reconstructions that capture detailed, subjective visual experiences, emphasizing the roles of hierarchical latent representations, compositional strategies, and modular architectures. Despite notable progress, challenges remain, such as achieving true zero-shot generalization for unseen images and accurately modeling the complex, subjective aspects of perception. We discuss the need for diverse datasets, refined evaluation metrics aligned with human perceptual judgments, and compositional representations that strengthen model robustness and generalizability. Ethical issues, including privacy, consent, and potential misuse, are underscored as critical considerations for responsible development. Visual image reconstruction offers promising insights into neural coding and enables new psychological measurements of visual experiences, with applications spanning clinical diagnostics and brain–machine interfaces.

After talking about the simple Linear combinations, then comes the hierarchical latent representations of visual images derived form deep neural networks(DNNs), these approaches now offer a pathway to reconstruct more complex and subjective visual experiences.

BMIs(Brain-machine interface) and BCIs(brain-computer interface). 

Another critical development in neural decoding was the introduction of population vectors, initially developed to predict movement direction from motor cortex activity (Georgopoulos et al. 1986, Salinas & Abbott 1994). This method proposed that the collective activity of a neural population could be linearly combined to generate a vector pointing to the intended movement direction.

这个很有意思，没想到90年代的科学家就已经想到如此了。

Reconsturcitoin means generalization capabilities.

### NeuroAI, a field focused on bridging artificial and biological neural networks 

The muiltilayered designs of hierarchical framework mirrored the brain's hierarchical processing stages. 

Visual recognition and generative models form a two-step pipeline that underpins our visual image reconstruction methods, as described in the following section ( Figure 1 ). This pipeline begins with a translator that maps brain activity to latent representations within a pretrained DNN-based recognition model. Next, a generator synthesizes visual images from these predicted (i.e., decoded) latent representations using a generative model. This approach enables a seamless transformation from neural signals to high-fidelity visual outputs, effectively bridging the gap between neural and computational representations.

The early work by Miyawaki et al. (2008) used contrast-based local image bases to decode visual images from brain activity. These bases captured basic visual local contrast features, reflecting the representations at lower layers of DNNs. They were limited in scope, representing only fundamental aspects of visual perception. In contrast, a DNN provides a hierarchical structure that parallels the human visual system, capturing different levels of detail, from simple features to complex objects. While intermediate feature representations are often nameless and faceless, making them challenging to interpret with simple parametric models or semantics, this alignment allows for a more accurate translation of brain activity into DNN activations, enhancing our understanding of visual processing.

A core concept in NeuroAI is the alignment between the hierarchical representations in DNNs and human visual processing

总体上就这样了，我看不出什么东西，毕竟是综述，但是至少知道了近年的方向和架构是采取的什么样的设计。

## Spurious reconstruction from brain activity

https://www.alphaxiv.org/zh/abs/2405.10078

Observations: Failed replication and convincing reconstruction from random data

<img width="1661" height="800" alt="x16" src="https://github.com/user-attachments/assets/01079a8e-1264-4c8e-b434-05b2fb85a161" />

**图2：UMAP可视化比较NSD（左）和Deeprecon（右）数据集的CLIP文本特征。橙色点代表测试样本，灰色点代表训练样本。NSD显示训练和测试分布之间存在显著重叠，而Deeprecon保持清晰分离。**

## the VAE [37] in the diffusion captures low-level visual codebooks. By mapping fMRI signals into the VAE latent space, the reconstruction process starts from a semantically blur prior instead of random noise, thus mitigating the stochasticity introduced by diffusion and improving reconstruction fidelity. Following form the peper of "BrainCognizer: Brain Decoding with Human Visual Cognition Simulation for fMRI-to-Image Reconstruction "

使用 fMRI 信号映射到 VAE 变分自编码器的潜空间，使得重建工作从语义性的模糊先验，而不是完全随机的噪音，从而减少了随机性；提升了重建的忠实度。

fMRI 信号和图像本身所携带的信息在“组织方式”上并不对等，这种不对称部分源于：人类感知物体时并不是逐像素、均匀地处理整张图，而是以“区域化”的方式进行——先由整体性的先验知识引导，重点关注某些区域；而图像在计算模型中通常是以“图像块（patch）”或“整图（global）”的粒度被处理的。

<img width="997" height="381" alt="图片" src="https://github.com/user-attachments/assets/a9ffb76c-50fa-4cf6-a1a7-207ccb85556d" />

CIM模块的详细信息：通过采用全景分割掩码和无监督聚类，我们聚合分层区域语义以模拟认知整合，从而提高区域内语义一致性。

看完了，感觉还行，但是 CCM 我有些不知道它在干嘛，姑且算是一种对齐的方式好了。然后范式是值得学习的，VAE提供的轮廓等信息，再加上解析出来的高级信息作为条件送入 diffusion model。

之后的重建要着重关注上层信息的解析。

## BrainCognizer: Brain Decoding with Human Visual Cognition Simulation for fMRI-to-Image Reconstruction（IEEE, 2026）

这篇文章主要值得学习的点在于少样本的高效训练，后期可以看一下。
