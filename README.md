# Native Autoregressive Few-step Video Diffusion Model

Official implementation of **Native Autoregressive Few-step Video Diffusion Model**.

[Haoyu Wu](https://cintellifusion.github.io/)<sup>1</sup>,
[Weiyang Jin](https://waynejin0918.github.io/home/)<sup>1,†</sup>,
[Sijin Chen](https://ch3cook-fdu.github.io/)<sup>1</sup>,
[Jun-hao Zhuang](https://zhuang2002.github.io/)<sup>2</sup>,
[Yaowei Li](https://yaoweili22.github.io/)<sup>2</sup>,
[Zihan Su](https://zihan-su.github.io/)<sup>2</sup>,
[Songchun Zhang](https://franklinz233.github.io/)<sup>2</sup>,
[Yuming Li](https://yuming.li/)<sup>2</sup>,
[Zeyue Xue](https://xuezeyue.github.io/)<sup>2</sup>,
[Xihui Liu](https://xh-liu.github.io/)<sup>1,*</sup>

<sup>1</sup> HKU MMlab &nbsp;&nbsp; <sup>2</sup> Joy Future Academy, JD

<sup>†</sup> Project leader &nbsp;&nbsp; <sup>*</sup> Corresponding author

[![arXiv](https://img.shields.io/badge/arXiv-2612.04334-b31b1b.svg)](https://arxiv.org/abs/2612.04334)
[![Project Page](https://img.shields.io/badge/Project-Page-4c71f2.svg)](https://native-ar-video.github.io/)
[![HF Papers](https://img.shields.io/badge/%F0%9F%A4%97-HF%20Papers-FFD21E.svg)](https://huggingface.co/papers/2612.04334)

## Abstract

We study whether we can train a native autoregressive video generation model without bidirectional pretraining. Video is a causal visual representation for temporal evolution, yet the common practice of training autoregressive video generators starts from a bidirectional pretrained model, requiring an additional ODE-init stage to bridge the gap between bidirectional and AR models, yielding suboptimal performance. Our method introduces (1) multi-step autoregressive video pretraining with an independent KV writer and Decoupled Muon optimizer for faster convergence and better performance; and (2) Causal Score Distillation (CSD) that removes the need for a bidirectional score model in few-step distillation. For image-to-video generation on UCF-101, our NAR consistently outperforms the bidirectional model by 21.5% and bidirectional–teacher-forcing training by 24.2% in FVD. Evaluated on VBench text-to-video generation, our NAR outperforms Wan2.1-1.3B and MAGI-1-4.5B, and is comparable to Causal Forcing. To the best of our knowledge, we present the first complete native autoregressive video pipeline from pretraining to few-step distillation, achieving high-quality, few-step video generators.

## Orbit Case

In the Orbit study, autoregressive training preserves scene structure over longer rollouts than bidirectional training. Both models generate beyond the training length in this comparison.

![Orbit comparison: ground truth, autoregressive and bidirectional generation over four turns](assets/orbit-case.png)

Frames 121, 242, 363 and 484 from the project page's extrapolation videos. Each column shows the same frame across all three rows. [Watch the Orbit comparison](https://native-ar-video.github.io/#orbit).

## Method

NAR uses two stages: native autoregressive pretraining followed by Causal Score Distillation.

![NAR method overview](assets/method-overview.png)

- **Decoupled Muon** separately normalizes the gradients from clean-history encoding and noisy-target denoising. It averages them before the Muon update.
- **Independent KV-cache writer** encodes earlier clean video blocks into a key-value cache. A separate reader uses this cache to denoise the next block. Both networks are trained jointly.
- **Causal Score Distillation (CSD)** trains a few-step generator with causal score models. The student generates from its own history, while both score models use the same clean ground-truth history.

## Results

Selected results from the paper's VBench text-to-video comparison. Throughput and latency are measured on a single H200 GPU.

| Model | VBench Total ↑ | Quality ↑ | Semantic ↑ | FPS ↑ | Latency (s) ↓ |
|:---|---:|---:|---:|---:|---:|
| Wan2.1-1.3B | 83.37 | 84.30 | 79.65 | 0.90 | 90.00 |
| MAGI-1-4.5B | 78.88 | 81.67 | 67.72 | 0.19 | 302.00 |
| Self Forcing | 83.74 | 84.48 | 80.77 | 22.50 | 0.31 |
| Causal Forcing | 84.04 | 84.59 | **81.84** | 22.50 | 0.31 |
| CMD | 80.38 | 82.11 | 73.47 | **44.07** | **0.04** |
| **NAR-2B-Multistep** | **84.70** | **85.47** | 81.61 | 1.33 | 2.71 |
| **NAR-0.6B-Multistep** | 84.33 | 85.25 | 80.65 | 1.40 | 2.80 |
| **NAR-0.6B-4step** | 83.14 | 85.17 | 75.01 | **44.07** | **0.04** |

## Demos

![Eight NAR video demos](assets/demo-grid.gif)

## Takeaway

Native autoregressive pretraining and causal distillation support strong video quality and fast few-step generation, without bidirectional video pretraining.

## Code

Coming soon.

## Citation

```bibtex
@misc{wu2026native,
  title = {Native Autoregressive Few-step Video Diffusion Model},
  author = {Haoyu Wu and Weiyang Jin and Sijin Chen and Jun-hao Zhuang and
            Yaowei Li and Zihan Su and Songchun Zhang and Yuming Li and
            Zeyue Xue and Xihui Liu},
  year = {2026},
  eprint = {2612.04334},
  archivePrefix = {arXiv},
  primaryClass = {cs.CV},
  url = {https://arxiv.org/abs/2612.04334}
}
```
