<img width="416" height="450" alt="image" src="https://github.com/user-attachments/assets/10656ed8-9500-4fe1-9d04-0d298afbbca5" />

<img width="3360" height="640" alt="image" src="https://github.com/user-attachments/assets/bf7135e3-58ae-4452-a4bd-f4afdcd6592f" />

上图为在不同分辨率下加入不同等级的 ground truth 低频信息后在高层重建下的成果，可以看到，强大的上层语义在低分辨率、低低频忠实度的情况下仍然紧紧攒住了最终效果，只有当低频信息不断加入、分辨率逐渐提高后，低级的重建图才有可能将其纠正过来。

<img width="3360" height="640" alt="image" src="https://github.com/user-attachments/assets/6412e96b-5b0e-4450-ac2f-2c63d3677c64" />

并且在很大程度上仍依赖着上层语义的提取，如果 Clip get 不到这层意思，将其歪曲成了另一种语义，那么底层重建再详细也白搭

<img width="373" height="731" alt="image" src="https://github.com/user-attachments/assets/32e604ba-05e6-4aec-add2-a92ead3c4d2a" />

尝试使用世界模型来提取高层语义，有可能避免clip先验作弊 and 测试世界模型的理解能力

高保真视觉神经解码（High-Fidelity Visual Neural Decoding）

把人脑变成模型   人脑的每一层切片类比成模型的每一层

有一个想法是把眼动的信息算入计算

## Brain Perception Decoder of Meta

VAE 大概是不好的，最近的都已经放弃了这一点。

Brain Interaction Transformer (BIT), allowing effective interactions between clusters of functionally-similar brain-voxels.

这玩意越看越不简单啊，与其他相比时，竟然能有这么好的直观上的忠实程度

BIT’s design is inspired by principles of brain organization. Neural processing is distributed across many regions rather than centralized. In the visual cortex, spatial information is organized retinotopically, preserving the layout of the visual field. Different aspects of visual representation such as color, shape, and higher-level semantic features are localized to distinct yet interconnected regions (Kandel et al., 2013).

读完后发现BIT的思想是极好的，按功能聚类分簇，部分Brain Token呈现出明显的对侧视野组织规律，还有一些Token表现出对人脸、肢体、文字等内容的选择性，再次印证了一定的视网膜拓扑映射。VGG和CLIP实际上由同一个BIT出发，架构完全相同，监督对象的不同决定了其分别输出低级toke和语义token，可是低级分支和语义分支又在多大程度上了获取相同的信息呢？

今天师兄还提到了**img2fMRI**的方向，可待研究。但是明天的组会怎么办？

## TODO：使用 MindEye 公开的 subj01 权重，复现 BrainCognizer 沿用的低层重建流程

 [mindeye-arxiv.org/html/2305.18274v2](https://arxiv.org/html/2305.18274v2)

<img width="775" height="403" alt="651cf446-ee01-4c01-8c27-146beedd4a3f" src="https://github.com/user-attachments/assets/32cd4b56-8fa7-448c-9e30-c9b8441f5d09" />
<img width="775" height="403" alt="87c48aa0-4b91-4d53-be98-aad998d2a6c3" src="https://github.com/user-attachments/assets/b4396d3b-fffc-4862-bb61-d4c0960d5266" />
<img width="775" height="403" alt="79594fa0-753f-46b7-ae5e-ff9c02f29f7c" src="https://github.com/user-attachments/assets/6e1f17d6-21f9-421f-b64c-d286c709e438" />
<img width="775" height="403" alt="1b542e40-4873-4ce8-ba18-36ee7b943831" src="https://github.com/user-attachments/assets/4fd3cc52-9936-48f4-a113-0bdec217a6e7" />
<img width="775" height="403" alt="2b8dbf99-f476-4e95-b8c4-26ce990ab11d" src="https://github.com/user-attachments/assets/00d89234-2a9b-4cc4-a660-b95bfbc00ed5" />
<img width="775" height="403" alt="797fd59e-ccaf-4c6f-8d92-e93c62fb52b8" src="https://github.com/user-attachments/assets/5eb9a541-e9d9-4193-b09c-c38c6491dc5c" />
<img width="775" height="403" alt="9e00e010-d0ed-4f44-bc5f-dd319d74b53b" src="https://github.com/user-attachments/assets/90e0fe15-c529-42de-83b6-c766dc899129" />
<img width="775" height="403" alt="f6c0d36a-e0b6-4f05-a5ac-98d0f0498d64" src="https://github.com/user-attachments/assets/61d4f822-afc7-4be8-b74b-31112c86a4f8" />
<img width="775" height="403" alt="f672daca-b503-46e6-9f9d-0217c815ee08" src="https://github.com/user-attachments/assets/f5391502-03e1-4de4-9d21-001ef2dad5d0" />
<img width="775" height="403" alt="2406f3a0-d30d-476f-b144-12a009e1d88c" src="https://github.com/user-attachments/assets/9b8ccdb7-4251-40b1-8d1b-367d34e4fb38" />
<img width="775" height="403" alt="30d61b44-f6a3-4441-84f9-b8463ab4aff7" src="https://github.com/user-attachments/assets/67402e71-dae3-4512-8676-a81b21fb57a8" />
<img width="775" height="403" alt="2024481e-e67f-4d7a-b474-4b19449845a4" src="https://github.com/user-attachments/assets/21793a35-5284-40a0-9c17-fcecd4d9d120" />
<img width="775" height="403" alt="4f821ab5-456d-4be5-928d-525b03de709c" src="https://github.com/user-attachments/assets/ef8c5a57-26ad-42c3-95d1-328c58c30bbc" />
<img width="775" height="403" alt="735f7369-6c13-4629-8300-00da1c17ac31" src="https://github.com/user-attachments/assets/a67ad656-683e-491a-961d-0160b45b4013" />
<img width="775" height="403" alt="c37501a8-2e08-4e89-98e7-c9e73184efd1" src="https://github.com/user-attachments/assets/243f97e8-f0cf-4e4c-af3e-a90d6744847a" />
<img width="775" height="403" alt="ff011514-9c0a-4cb3-9f9b-31ea43841c59" src="https://github.com/user-attachments/assets/c52bb143-4c47-46c0-a05e-e3a710a88fbd" />
<img width="775" height="403" alt="e64468f4-2391-48ba-b837-6adb9efbc85b" src="https://github.com/user-attachments/assets/a64c7724-0703-4eee-bf50-6a7d286417cd" />
<img width="775" height="403" alt="98bb1544-e88e-4299-b3b6-0f7fad2939fd" src="https://github.com/user-attachments/assets/7a93731a-3993-42a0-8ba0-44c6ec7f271b" />
<img width="775" height="403" alt="3f8bfbd9-0154-4b53-a3e7-f5f423132aec" src="https://github.com/user-attachments/assets/94f137c4-b24b-4567-8371-303c0445b145" />
<img width="775" height="403" alt="8981495c-0e4c-4d80-98e1-c86344cc26ae" src="https://github.com/user-attachments/assets/dc726351-3ad9-4516-ac0f-502bdc25e6b0" />
<img width="775" height="403" alt="b37a9c76-6947-424c-95ee-825c549df7a8" src="https://github.com/user-attachments/assets/7fc75b5c-bc7f-4c58-8614-16d272a27e85" />


效果好差...

讨论低级重建效果对于高级重建效果的影响的显著性：
- 1. 位置：低级图移动，高级图怎么变
  2. 低级图的优化，高级图是否有改善

如果扩散结果会稳定地跟随低级图移动，就有理由投入时间改进 fMRI 的空间解码；如果在当前设置下几乎不跟随，有限研究的就应该是扩散模型如何使用这个条件，或者转而研究对于 fMRI 的高级解码。

**在高层语义条件和扩散参数固定时，从 fMRI 解码出的初始图，其像素相关、主体位置和轮廓准确度的改善，分别能在多大程度上传递到最终重建图？**

重建对比：效果是 disgusting

<img width="768" height="280" alt="ca73d3ef-a579-4efa-bfc2-adf1183b6c0d" src="https://github.com/user-attachments/assets/b0ace495-fb99-4e57-a966-a01d9d7926a8" />
<img width="768" height="280" alt="e4cd5f80-cc5e-4547-9a53-416afdb8287f" src="https://github.com/user-attachments/assets/3e1e8e1c-32bd-42e8-9589-6837b991d789" />

对低级图做了17×17均值模糊处理之后，重建效果竟然惊人的相似，这说明了语义信息可能控制了绝大多数，下面是更多的对比：

<img width="768" height="280" alt="822e2487-a96f-4d49-9805-4d92b650b96d" src="https://github.com/user-attachments/assets/cb3670ac-29f0-48d2-b19b-1901c0280679" />
<img width="768" height="280" alt="90ebbe01-bfd4-46c4-9ce8-f32106cde6fd" src="https://github.com/user-attachments/assets/13ea06d9-47ee-4ef5-85b3-0a2279f75bee" />

<img width="768" height="280" alt="7c4c2fd5-0ced-4688-8929-3b563e2caf19" src="https://github.com/user-attachments/assets/525106c6-1db7-4b03-98b6-07daafb194c5" />
<img width="768" height="280" alt="80ecf61f-0e2b-4001-be8e-b16c0c20bc3d" src="https://github.com/user-attachments/assets/f2fa65ce-7546-4e2f-8d76-96fec775eef7" />

<img width="768" height="280" alt="a1acebf4-849c-4df4-815e-472e776fe481" src="https://github.com/user-attachments/assets/97d8b04c-e288-423f-bb5d-2cb2c9c33683" />
<img width="768" height="280" alt="df7e3793-0b82-4714-9e5e-8d9b2c7fd162" src="https://github.com/user-attachments/assets/ba1dc0c1-b582-46f9-b768-b39b87a1169f" />

但是或许也可以说明高级重建在语义上保持的是很好的。

## TODO：这样的比较不够彻底，接下来我要把语义单独的送入扩散中，做 zero-shot 。

已有这样的测试，SSIM 结构相似度得到很微小的变化， PixCorr得到小幅的上升，这答案无疑是悲观的。直观上来看，这意味着从随机的噪声中进行高级重建的效果几乎和从低级像素图中得来的一样，说明了低级像素图的贡献很低很低。

<img width="598" height="242" alt="image" src="https://github.com/user-attachments/assets/4d341fa3-a2ae-4a53-836c-25b18369c987" />

这篇有点久了，我再读读更新的文章

<img width="820" height="168" alt="image" src="https://github.com/user-attachments/assets/743711e8-5a40-4a49-9e11-5822cecdc292" />

<img width="820" height="275" alt="image" src="https://github.com/user-attachments/assets/8281da33-76dd-4ebb-8a34-26cc66824e2c" />

效果竟然能都挺不错的，深度头和颜色头很好的起到了作用：https://ieeexplore.ieee.org/document/10483647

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
