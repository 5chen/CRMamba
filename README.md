# [AAAI 2027] Causality-Relaxed Mamba for Image Restoration

[Chen Wu](https://github.com/5chen)<sup>1</sup>, [Yuning Cui](https://www.ce.cit.tum.de/en/air/people/yuning-cui/)<sup>2</sup>, Yuheng Sun<sup>1</sup>, Weidong Jiang<sup>1</sup>, Shengxi Li<sup>3</sup>, [Jingyuan Xia](https://www.xiajingyuan.com/)<sup>1,†</sup>

<sup>1</sup> National University of Defense Technology, <sup>2</sup> Technical University of Munich, <sup>3</sup> Beihang University

† Corresponding author

[![AAAI 2027](https://img.shields.io/badge/AAAI-2027-blue.svg)](https://aaai.org/conference/aaai/aaai-27/)

**The code is being prepared for public release.**

---

## Overview

<p align="center">
  <img src="assets/crmamba-framework.png" width="95%" alt="CRMamba architecture with an asymmetric encoder-decoder, CRSSM, and FSFN">
</p>

Image restoration relies on local details and degradation cues distributed across the image. In a visual Mamba scan, the current hidden state is formed from the tokens visited so far. **CRMamba** relaxes this restriction by giving regions outside the scan prefix a direct path into the recurrent state update. The model generates frequency evidence from the 2D feature map before serialization and aligns it with the scan positions. Once written into the current state, that evidence can propagate to later positions.

<p align="center">
  <img src="assets/crmamba-state-formation.png" width="80%" alt="Comparison of scan redesign, feature compensation, readout enhancement, and CRMamba's direct evidence writing">
  <br>
  <em>(a) Scan redesign, (b) feature compensation, (c) readout enhancement, and (d) CRMamba's state-transition update.</em>
</p>

### Key Components

- **Causality-Relaxed State Space Module (CRSSM)** combines the Regional Frequency Evidence Generator (RFEG), which constructs spatially aligned evidence from the 2D feature field, with the Causality-Relaxed State Space Equation (CRSSE), which maps that evidence directly into the hidden-state update.
- **Frequency-Selective Feed-Forward Network (FSFN)** combines gated local feature transformation with patch-wise frequency filtering to refine textures and structures. CRMamba uses FSFN in the encoder and refinement stages and pairs it with CRSSM in the decoder.

## Results

Expand a benchmark to view selected comparisons from the paper. PSNR is reported in dB.

### Single-Degradation Restoration

<details>
<summary><strong>Haze4K · Image Dehazing</strong></summary>

| Method | PSNR | SSIM | Params (M) |
| --- | ---: | ---: | ---: |
| MBTF V1 | 34.47 | 0.99 | 7.43 |
| ConvIR-L | 34.50 | 0.99 | 14.83 |
| MBTF V2 | 34.92 | 0.99 | 7.29 |
| BioIR-B | 35.62 | 0.99 | 7.28 |
| **CRMamba-B (Ours)** | 36.15 | 0.99 | 7.46 |

</details>

<details>
<summary><strong>Haze1K · Remote-Sensing Image Dehazing</strong></summary>

Each haze-level column reports PSNR / SSIM.

| Method | Moderate | Thick | Thin | Params (M) | FLOPs (G) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Uformer | 25.15 / 0.933 | 20.60 / 0.820 | 21.99 / 0.887 | 20.63 | 43.86 |
| DehazeFormer | 25.68 / 0.938 | 22.25 / 0.835 | 24.25 / 0.909 | 4.63 | 48.64 |
| FMambaIR | 25.82 / 0.939 | 22.65 / 0.850 | 24.57 / 0.912 | 7.48 | 21.62 |
| PGH²Net+ | 26.42 / 0.977 | 21.91 / 0.950 | 25.09 / 0.979 | 1.69 | 17.00 |
| **CRMamba-T (Ours)** | 26.59 / 0.924 | 22.75 / 0.859 | 25.61 / 0.967 | 1.32 | 13.86 |

</details>

<details>
<summary><strong>Snow100K · Image Desnowing</strong></summary>

| Method | PSNR | SSIM | Params (M) |
| --- | ---: | ---: | ---: |
| ConvIR-B | 33.92 | 0.96 | 8.63 |
| MBTF-L V2 | 34.01 | 0.96 | 7.29 |
| PEUNet | 34.33 | 0.96 | 4.93 |
| BioIR-B | 34.44 | 0.96 | 7.28 |
| **CRMamba-B (Ours)** | 34.51 | 0.96 | 7.46 |

</details>

<details>
<summary><strong>SPA-Data · Real-World Image Deraining</strong></summary>

| Method | PSNR | SSIM | Params (M) |
| --- | ---: | ---: | ---: |
| NeRD-Rain-S | 48.90 | 0.9936 | 10.53 |
| FourierMamba | 49.18 | 0.9931 | 17.62 |
| DSwinIR | 49.19 | 0.9938 | 24 |
| BioIR-B | 49.39 | 0.9933 | 7.28 |
| **CRMamba-B (Ours)** | 49.57 | 0.9938 | 7.46 |

</details>

<details>
<summary><strong>LOLv2-S · Low-Light Enhancement</strong></summary>

| Method | PSNR | SSIM | Params (M) | FLOPs (G) |
| --- | ---: | ---: | ---: | ---: |
| MambaIR | 25.55 | 0.929 | 4.30 | 60.66 |
| Retinexformer | 25.67 | 0.930 | 1.61 | 15.57 |
| CIDNet | 25.70 | 0.942 | 1.88 | 7.57 |
| MambaLLIE | 25.87 | 0.940 | 2.28 | 20.85 |
| **CRMamba-T (Ours)** | 25.90 | 0.945 | 1.32 | 13.86 |

</details>

### All-in-One Restoration

<details>
<summary><strong>Five-Task All-in-One Restoration</strong></summary>

Results are averaged across dehazing, deraining, denoising, deblurring, and low-light enhancement.

| Method | Avg. PSNR | Avg. SSIM | Params (M) |
| --- | ---: | ---: | ---: |
| AdaIR | 30.20 | 0.910 | 29 |
| R2R | 30.48 | 0.921 | 19 |
| MoCE-IR | 30.58 | 0.919 | 25 |
| DFPIR | 30.64 | 0.913 | 31 |
| HOGformer-L | 30.70 | 0.914 | 17 |
| **CRMamba-L (Ours)** | 30.94 | 0.921 | 16 |

</details>

<details>
<summary><strong>Three-Task All-in-One Restoration</strong></summary>

One model handles dehazing on SOTS, deraining on Rain100L, and Gaussian denoising on BSD68 at three noise levels. Each result cell shows PSNR / SSIM. The average gives equal weight to the five test conditions.

| Method | SOTS | Rain100L | BSD68 (σ = 15) | BSD68 (σ = 25) | BSD68 (σ = 50) | Average | Params (M) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| PromptIR | 30.58 / 0.974 | 36.37 / 0.972 | 33.98 / 0.933 | 31.31 / 0.888 | 28.06 / 0.799 | 32.06 / 0.913 | 36 |
| StarIR-B | 30.89 / 0.979 | 38.50 / 0.984 | 34.17 / 0.936 | 31.51 / 0.893 | 28.26 / 0.806 | 32.67 / 0.920 | 9 |
| AdaIR | 31.06 / 0.980 | 38.64 / 0.983 | 34.12 / 0.935 | 31.45 / 0.892 | 28.19 / 0.802 | 32.69 / 0.918 | 29 |
| VLU-Net | 30.71 / 0.980 | 38.93 / 0.984 | 34.13 / 0.935 | 31.48 / 0.892 | 28.23 / 0.804 | 32.70 / 0.919 | 35 |
| MoCE-IR | 31.34 / 0.979 | 38.57 / 0.984 | 34.11 / 0.932 | 31.45 / 0.888 | 28.18 / 0.800 | 32.73 / 0.917 | 25 |
| **CRMamba-L (Ours)** | 31.43 / 0.978 | 38.51 / 0.984 | 34.03 / 0.935 | 31.45 / 0.892 | 28.27 / 0.806 | 32.74 / 0.919 | 16 |

</details>

<details>
<summary><strong>Direct Denoising Transfer</strong></summary>

The five-task model is applied directly to BSD68, Urban100, and Kodak24 at noise levels σ = 15, 25, and 50.

| Method | Avg. PSNR |
| --- | ---: |
| InstructIR-5D | 31.44 |
| IDR | 31.48 |
| MoCE-IR | 31.52 |
| AdaIR | 31.55 |
| **CRMamba-L (Ours)** | 31.83 |

</details>

### Composite-Degradation Restoration

<details>
<summary><strong>LOLBlur · Joint Low-Light Enhancement and Deblurring</strong></summary>

| Method | PSNR | SSIM | Params (M) |
| --- | ---: | ---: | ---: |
| Restormer | 26.72 | 0.902 | 26.13 |
| DarkIR-M | 27.00 | 0.883 | 3.31 |
| DarkIR-L | 27.30 | 0.898 | 12.96 |
| DSwinIR | 27.33 | 0.909 | 24 |
| **CRMamba-S (Ours)** | 27.41 | 0.843 | 2.98 |

</details>

<details>
<summary><strong>CDD11 · Single and Composite Degradations</strong></summary>

Results are averaged across all 11 degradation categories.

| Method | Avg. PSNR | Params (M) |
| --- | ---: | ---: |
| OneRestore | 28.47 | 6 |
| MoCE-IR-S | 29.05 | 11 |
| ViVNet-T | 29.20 | 1 |
| BioIR-T | 29.52 | 1 |
| **CRMamba-S (Ours)** | 30.44 | 3 |

</details>

## Implementation Details

### Training Settings

All experiments use PyTorch on NVIDIA Tesla A100 80 GB GPUs. Training uses L1 losses in both the spatial and frequency domains.

| Restoration setting | Training duration | Initial learning rate |
| --- | --- | ---: |
| Single and composite degradation | Typically 300K iterations | `1e-3` |
| Three-task all-in-one | 100 epochs | `2e-4` |
| Five-task all-in-one | 150 epochs | `2e-4` |

Single- and composite-degradation models use Adam with cosine annealing down to `1e-7`. Both all-in-one settings use `128 × 128` patches, a batch size of 32, and random horizontal and vertical flips.

### Model Variants

All four variants use three encoder-decoder levels. Block counts are listed per resolution level, and refinement blocks are applied after decoding. FLOPs are measured on a `3 × 256 × 256` input.

| Variant | Channel widths | Blocks per level | Refinement blocks | Params (M) | FLOPs (G) |
| --- | --- | --- | ---: | ---: | ---: |
| CRMamba-T | `[32, 64, 128, 128, 64, 32, 32]` | `[1, 1, 2]` | 4 | 1.32 | 13.86 |
| CRMamba-S | `[36, 72, 144, 144, 72, 36, 36]` | `[2, 2, 4]` | 4 | 2.98 | 26.77 |
| CRMamba-B | `[48, 96, 192, 192, 96, 48, 48]` | `[3, 3, 6]` | 4 | 7.46 | 62.59 |
| CRMamba-L | `[48, 96, 192, 192, 96, 48, 48]` | `[6, 6, 14]` | 4 | 16.32 | 119.24 |

## Citation

```bibtex
@inproceedings{wu2027crmamba,
  title     = {Causality-Relaxed Mamba for Image Restoration},
  author    = {Wu, Chen and Cui, Yuning and Sun, Yuheng and Jiang, Weidong and
               Li, Shengxi and Xia, Jingyuan},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```

## Acknowledgments

We thank Yuning Cui, Wenqi Ren, and Alois Knoll for releasing the [BioIR codebase](https://github.com/c-yn/BioIR), which our implementation builds on.
