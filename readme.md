# :thought_balloon: ACS2R: Appearance-Conditioned Spectral–Spatial Restoration for Low-Light Remote Sensing Images
<div align=center>
  <a href="https://github.com/miguelag99/Efficient-Instance-Prediction/blob/main/CHANGELOG.md">
    <img src="https://img.shields.io/badge/Changelog-v1.1.2-2ea44f" alt="CHANGELOG">
  <a href="https://pytorch.org">
    <img src="https://img.shields.io/badge/PyTorch-2.9-EE4C2C.svg?style=flat&logo=pytorch" alt="pytorch">
  </a>
  <a href="https://lightning.ai/docs/pytorch/stable/">
    <img src="https://img.shields.io/badge/Lightning-2.2.3-purple?style=flat&logo=lightning" alt="Lightning">
  </a>
</div>

<p align="center">
  Jin Kuang, Xin Liu, Bin Xiong, Xianhua Zhang, and Kehua Guo<sup>*</sup>.
</p>

:eye: **This repository contains the official Pytorch implementation of training & evaluation code for [[ACS2R]](https://github.com/gasking/ACS2R)**
> [!IMPORTANT]
> **The source code and training configurations will be released only after the paper is accepted.** 
> The implementation is not publicly available at this time.

## Abstract
<p style="text-align: justify;"><strong>Low-light remote sensing image restoration is particularly challenging due to variations in ground sampling distance (GSD), sensor-dependent noise, and the large spatial extent of Earth observation imagery. These factors complicate the recovery of consistent object appearance and fine-grained structures, particularly in scenes containing densely distributed buildings and extensive textures. Moreover, weak structural responses are susceptible to illumination-induced interference and noise, making simultaneous appearance correction and detail restoration challenging. To address these challenges, we propose an Appearance-Conditioned Spectral-Spatial Restoration framework (ACS2R) that integrates coarse appearance guidance with feature-level residual refinement. Specifically, ACS2R first performs approximation-domain appearance modeling through discrete wavelet decomposition. A Progressive Luminance Adaptive Enhancement (PLAE) estimates an image-adaptive correction factor to adjust coarse luminance responses, while a Decoupled Degradation Interaction (D2I) facilitates interactions between the original and adjusted approximation features to refine coarse appearance representations. The resulting appearance guidance is then jointly encoded with the original low-light image for subsequent spectral-spatial restoration. An Adaptive Gaussian Kernel Denoising (AGKD) employs learnable Gaussian-shaped Fourier-domain weighting to modulate residual spectral responses, while a Multi-Scale Global Color Correction (MS2C) aggregates multi-scale spatial context to refine structural details and chromatic consistency. The complementary features are fused to reconstruct the enhanced image. Extensive experiments on low-light remote sensing benchmarks, real-world cross-domain remote sensing datasets, and natural-scene low-light datasets demonstrate the effectiveness of ACS2R in restoration accuracy, visual quality, and cross-domain generalization. Code is available at:  ACS2R.</strong></p>

<div align="center">
  <img src="figures/Motivation.png" height=1300" width="1000">
</div>

## Overframe
<div align="center">
  <img src="figures/Overframe.png" height="800" width="1000">
</div>



## Installation
*We use [Pytorch2.9.0 + CUDA128] as  a software configuration environment.*

### Environment Installation
```
conda create -n ACS2R python=3.9.13
conda activate ACS2R
conda install pytorch torchvision torchaudio cudatoolkit -c pytorch

pip config set global.index_url=http://mirrors.aliyun.com/pypi/simple/
pip install numpy==1.24.4
pip install Pillow==9.3.0
tensorboardX==2.6.2.2
```

## Dataset 
<p style="text-align: justify;"> 
Reference Datasets. Two low-light remote sensing benchmarks are used for evaluation. iSAID-dark contains high-resolution rural and urban scenes. The 751 images are randomly cropped into 500×500 patches, yielding 3,755 paired
images for training and 66 pairs for testing. iSAID-dark (high
pixel) is a 1080P subset containing 72 test images. To
further evaluate the generalization of the proposed method to
natural low-light scenes, we adopt LOLv1, LSRW-Huawei,
and LSRW-Nikon. LOLv1 contains 485/15 training/test
pairs. LSRW-Huawei, captured using a Huawei P40 Pro,
contains 2,450/30 training/test pairs, while LSRW-Nikon,
captured using a Nikon D7500, contains 3,150/20 training/test
pairs. Non-Reference Datasets. To further evaluate the generalization ability and robustness of the proposed model in real-world scenarios, cross-dataset evaluations are conducted
on two low-light remote sensing datasets: DarkRS, containing 86 images, and U3D, containing 100 test images at a resolution of 3840×2160 (4K).</p>


## *Results*
### *Result on the iSAID and iSAID(High-Pixel) Datasets*
<div align="center">
  <img src="./figures/ISAID.png" height="400" width="600">
</div>



### *Visualization results of various state-of-the-art methods on the iSAID and iSAID(High-Pixel)  dataset.* 
<div align="center">
  <img src="./figures/ISAID-vis.png" height="600" width="600">
</div>

### *Result on the LOLV1 Datasets*
<div align="center">
  <img src="./figures/LOLV1.png" height="450" width="500">
</div>



### *Visualization results of various state-of-the-art methods on the LOLv1  dataset.* 
<div align="center">
  <img src="./figures/LOLV1-vis.png" height="400" width="500">
</div>


### *Result on the LSRW (Huawei and Nikon) Datasets*
<div align="center">
  <img src="./figures/LSRW.png" height="400" width="500">
</div>



### *Visualization results of various state-of-the-art methods on the LSRW-Huawei  dataset.* 
<div align="center">
  <img src="./figures/Huawei-vis.png" height="400" width="800">
</div>

### *Visualization results of various state-of-the-art methods on the LSRW-Nikon  dataset.* 
<div align="center">
  <img src="./figures/nikon-vis.png" height="400" width="800">
</div>

### *Visualization results of various state-of-the-art methods on the U3D and Darks dataset.* 
<div align="center">
  <img src="./figures/RSG.png" height="1000" width=1200">
</div>

## Ablation Study

### **1. Effectiveness of Appearance Guidance.**
<div align="center">
  <img src="./figures/Guide.png" height="300" width="350">
</div>


### **2.Effectiveness of Network Components.**
<div align="center">
  <img src="./figures/Component.png" height="200" width="400">
</div>





###  **3. Limitations and Future work**
<p style="text-align: justify;"> Although our method achieves promising performance
across benchmark datasets, it still exhibits limitations under
challenging conditions with insufficient detail and illumination
cues or severe light-source interference. As shown in Fig. 13,
both our method and existing approaches struggle to recover
fine-grained details when structural cues are unavailable, often
resulting in color artifacts, blurring, and detail loss. Moreover,
under strong light-source interference, our method cannot fully
adapt exposure based on coarse appearance representations.
Nevertheless, our method maintains competitive image fidelity
in real-world generalization scenarios. Compared with existing
methods, coarse appearance guidance provides constraints
for final enhancement, mitigating overexposure and arbitrary
enhancement under challenging illumination and insufficient
detail conditions. **Future work** will explore physical modeling
and multimodal semantic priors for more reliable object-aware
restoration.</p>
<div align="center">
  <img src="./figures/failure.png" height="300" width="600">
</div>

## License
 The code is released under the MIT license[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT).




## Contact
For questions about this work, please contact [[Jin Kuang]](mailto:gasking@csu.edu.cn).
