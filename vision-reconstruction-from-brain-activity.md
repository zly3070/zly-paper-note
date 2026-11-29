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

我发现在视野中央有视觉显著性的图像重建效果明显更好，这或许和眼动有关，值得考察一下。

## Visual Image Reconstruction from Brain Activity via Latent Representation, Annual Review of Vision Science 11 2025

The image identification was still constrained by the candidate image set. Even more challenging is visual image reconstruction, which decodes visual perception into an image, free from the constraint of categories.

A possible approach is to utilize the retinotopy in the early visual cortex. The retinotopy associates the specific visual field location to the active cortical location, or voxel, providing a mapping from the visual field to the cortical voxels (Engel et al., 1994; Sereno et al., 1995). Thus, one may predict local contrast information by monitoring the fMRI signals corresponding to the retinotopy map of the target visual field location. The retinotopy can be further elaborated using a voxel receptive-field model. By inverting the receptive-field model, a presented image can be inferred given the brain activity consistent with the retinotopy (Thirion et al., 2006).

**It may not be optimal.** We should take the activity patterns into consideration, for instance the muiltuvoxel patterns are not taken into account for the prediction of the visiual stimulus.

