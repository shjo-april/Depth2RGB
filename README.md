<div align="center">

<h1>Depth-to-RGB: Repurposing a Frozen Depth Estimator for Geometry-Guided Compositing</h1>

<h3>ICLR 2027</h3>

<p>
  <a href="https://shjo-april.github.io/Depth2RGB/"><img src="assets/links/project.svg" alt="Project page"></a>
  <a href="https://arxiv.org/pdf/2610.09125"><img src="assets/links/paper.svg" alt="Read the paper (PDF)"></a>
  <a href="https://arxiv.org/abs/2610.09125"><img src="assets/links/arxiv.svg" alt="Abstract on arXiv, 2610.09125"></a>
  <a href="#presentation"><img src="assets/links/video.svg" alt="Depth-to-RGB Video Presentation"></a>
  <a href="#code-release"><img src="assets/links/code.svg" alt="Read the code and data release plan"></a>
</p>

<p><a href="https://shjo-april.github.io/">Sanghyun Jo</a><sup>1,†</sup>, Chae Yeon Lim<sup>1,2</sup>, <a href="https://tdrlee.github.io/">Donghwan Lee</a><sup>1</sup>, Sihyun Kim<sup>1</sup>, <a href="https://sites.google.com/view/sooyekim">Soo Ye Kim</a><sup>3</sup>, <a href="https://aibl.snu.ac.kr/pi-information">Kyungsu Kim</a><sup>1,†</sup><br>
<sup>†</sup> Corresponding authors: <a href="mailto:sanghyun.jo@snu.ac.kr">sanghyun.jo@snu.ac.kr</a>, <a href="mailto:kyskim@snu.ac.kr">kyskim@snu.ac.kr</a></p>

<p><sup>1</sup> <img src="assets/logos/snu.png" height="32" alt=""> Seoul National University &nbsp; · &nbsp; <sup>2</sup> <img src="assets/logos/ogq.png" height="21" alt="OGQ"> &nbsp; · &nbsp; <sup>3</sup> <img src="assets/logos/adobe.png" height="21" alt="Adobe"> Research</p>

</div>

<div align="center">
<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="assets/cover-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/cover.png">
  <source media="(max-width: 600px)" srcset="assets/cover-mobile.gif">
  <img src="assets/cover.gif" width="100%" alt="From Background Depth to Composite Depth &amp; RGB. A reclining cat appears in the Stage-1 Composite Depth. This map stays visible through 28 RGB estimates and the Output Composite Result (RGB).">
</picture>
<br><em>The reference cat is standing. Its ears and extended foreleg already appear in the Stage-1 Composite Depth, in a reclining pose. That depth stays fixed through all 28 RGB estimates.</em>
</div>

## 💡 TL;DR

A bare rock has no depth signal for a teddy bear. **D2R predicts the depth of the scene with the bear already sitting on it.** The RGB renderer then follows that shape as it adds fur, color, and shading.

<div align="center">
  <img src="assets/diagonal.png" width="580" alt="The same rock before and after insertion. In each panel, depth is above the diagonal and RGB below. Only the right panel contains the bear.">
  <br><em>Left: the empty rock. Right: the seated bear. Above each diagonal is depth, below it is RGB.</em>
</div>

<a name="presentation"></a>

## 🎬 Depth-to-RGB Video Presentation

https://github.com/user-attachments/assets/603fc721-07ce-4715-8c9d-075a1ca44a2d

[English captions (WebVTT)](media/english.vtt)

## 📊 Results on unseen object categories

On 139 edits from 82 source scenes in the AnyInsertion++ category-disjoint split, D2R reduces depth error in the Output Composite Result (RGB) from **0.119 to 0.067** and raises PSNR from **21.6 to 24.0 dB** relative to the RGB-only baseline. The two AnyInsertion++ evaluation splits contain 426 paired edits in total.

| Geometry strategy | Output Composite Result (RGB) depth AbsRel ↓ | PSNR (dB) ↑ |
| --- | ---: | ---: |
| RGB-only baseline | 0.119 | 21.6 |
| Heuristic depth fusion | 0.098 | 20.3 |
| Joint depth and RGB denoising | 0.080 | 22.2 |
| **D2R** | **0.067** | **24.0** |

### How close is Stage-1 Composite Depth to Ground-Truth Composite Depth?

| Input Background (RGB) | Output Composite Result (RGB) | Stage-1 Composite Depth | Ground-Truth Composite Depth |
| --- | --- | --- | --- |
| <img src="assets/comparison/fork-bg.jpg" width="200" alt="Input Background (RGB) shows a bare patterned tabletop"> | <img src="assets/comparison/fork-rgb.jpg" width="200" alt="Output Composite Result (RGB) shows a fork lying diagonally across the tabletop"> | <img src="assets/comparison/fork-pred.jpg" width="200" alt="Stage-1 Composite Depth shows the shape of the fork handle and tines"> | <img src="assets/comparison/fork-gt.jpg" width="200" alt="Ground-Truth Composite Depth from the paired photograph of the fork"> |
| <img src="assets/comparison/bear-bg.jpg" width="200" alt="Input Background (RGB) shows a bare rock"> | <img src="assets/comparison/bear-rgb.jpg" width="200" alt="Output Composite Result (RGB) shows a teddy bear sitting on the rock"> | <img src="assets/comparison/bear-pred.jpg" width="200" alt="Stage-1 Composite Depth shows the shape of the seated bear"> | <img src="assets/comparison/bear-gt.jpg" width="200" alt="Ground-Truth Composite Depth from the paired photograph of the seated bear"> |

The fork is added to a bare tabletop and the teddy bear to a bare rock. Compare the fork's tines and the bear's paws in the two depth maps. Each row uses one crop, and both maps use the same color scale. Ground-Truth Composite Depth is the relative depth estimated from the paired photograph with the object in place. Stage-1 full-frame AbsRel is 0.01356 for the fork and 0.04386 for the bear.

[Refrigerator and scissors replacements](media/composite-depth-examples.jpg) · [Scissors boundary wipe](media/depth-wipe.gif)

### How does Stage-1 Composite Depth compare with diffusion?

The diffusion baseline adapts the depth-generation strategy of **3DIS** to reference-based compositing. It uses FLUX.1-Fill + Redux to denoise a composite depth map from background and reference depth in 28 steps. D2R uses the object reference to correct a frozen depth estimator's features and decodes the map in one pass. [Comparison setup](https://arxiv.org/html/2610.09125v1#A3.SS2.SSS2)

<picture>
  <source media="(max-width: 600px)" srcset="assets/stage1-depth-examples-mobile.jpg">
  <img src="assets/stage1-depth-examples.jpg" width="100%" alt="Matched crops of an empty tabletop and shelf, their paired RGB photographs, and the three depth maps. Diffusion puts the fork handle too far forward and exaggerates the picture frame's relief. Stage-1 Composite Depth follows the fork's shallow profile and the frame's flatter face in the Ground-Truth Composite Depth.">
</picture>

Look at the red fork handle and the raised rim of the picture frame in the diffusion column. In the paired scenes, the fork lies close to the tabletop and the frame has a flatter face. Each row shows the same crop and uses one background-aligned depth scale (warm is nearer). The values beneath the predictions measure AbsRel inside the object.

Across **139 held-out edits**, full-frame depth error before RGB synthesis falls from **0.1740** for fine-tuned diffusion to **0.0751** for D2R, a **56.8% reduction**. Both predictors trained on the same pairs for 50,000 iterations. The example maps above come from a separate diffusion run on those edits (full-frame AbsRel 0.18234). The chart reports the paper's benchmark run. [Table C5](https://arxiv.org/html/2610.09125v1#A3.T5)

![Stage-1 full-frame depth AbsRel, in-distribution and held-out respectively. Frozen depth estimator 0.1168 and 0.1506. Pretrained FLUX diffusion 0.1262 and 0.1792. Fine-tuned FLUX diffusion 0.1067 and 0.1740. D2R 0.0462 and 0.0751. Lower is better.](assets/stage1-diffusion-comparison.png)

## 🔍 From Background Depth to Composite Depth & RGB

- **Stage-1 Composite Depth.** The reference object and placement mask correct the frozen depth encoder's features for the Input Background (RGB). During training, the target is the encoder output for the paired completed photograph. At inference, the frozen decoder predicts the composite depth in one pass.
- **Stage-2 Depth-to-RGB.** The renderer keeps the predicted depth fixed as it generates the Output Composite Result (RGB). Follow the gaps between the ladder rungs or the cat's reclining back across the last three columns.

<div align="center">
  <img src="assets/process.jpg" width="100%" alt="Two recorded insertions from Input Background (RGB) through Stage-1 Composite Depth, an early RGB estimate and the Output Composite Result (RGB).">
</div>

<details>
<summary><strong>Ladder and cat insertions</strong></summary>

![The yard gains ladder rails and rungs while the gaps remain open. The cat takes its reclining pose. In each run, the depth map stays fixed through 28 RGB estimates.](assets/hero.gif)

The ladder is an in-distribution example. The cat belongs to a held-out category. Each replay starts with Background Depth and Input Background (RGB), then shows Stage-1 Composite Depth alongside all 28 RGB estimates and the Output Composite Result (RGB).

</details>

### What should Stage 1 predict?

![Stage-1 Composite Depth error at 50K updates for decoded-depth versus completed-scene feature supervision. Full-frame AbsRel is 0.06369 versus 0.04620 on in-distribution edits and 0.10228 versus 0.07507 on held-out categories. Lower is better.](assets/supervision.png)

With the same injector, data, seed, and 50K updates, supervising the completed scene's encoder features lowers full-frame error by 27.5% on in-distribution edits and 26.6% on held-out categories. It also skips the backward pass through the frozen decoder (revised manuscript, Table 5).

<details>
<summary>Full-frame AbsRel by split</summary>

| Stage-1 supervision | Decoder backpropagation | In-distribution ↓ (287&nbsp;edits) | Held-out categories ↓ (139&nbsp;edits) |
| --- | :---: | ---: | ---: |
| Decoded depth | Yes | 0.06369 | 0.10228 |
| **Completed-scene encoder features** | **No** | **0.04620** | **0.07507** |

</details>

In the picture-frame example above, feature supervision improves full-frame error relative to training the same predictor on decoded depth. Decoded-depth supervision gives lower error inside the frame and along its boundary.

### Does Stage 1 transfer across depth estimators?

Adding a reference-conditioned injector reduces full-frame composite depth error for **all 12 tested configurations across six estimator families**, on both evaluation splits. Each frozen estimator supplies its own target depth from the paired completed photograph, so the comparison is within each row. [Table C4](https://arxiv.org/html/2610.09125v1#A3.T4)

<details>
<summary>Full-frame AbsRel by depth estimator (frozen → with D2R)</summary>

| Depth estimator | Encoder | In-distribution ↓ (287 edits) | Held-out categories ↓ (139 edits) |
| --- | --- | ---: | ---: |
| Depth Anything V1 | ViT-S | 0.126 → 0.056 | 0.183 → 0.100 |
| Depth Anything V1 | ViT-B | 0.119 → 0.049 | 0.174 → 0.088 |
| Depth Anything V1 | ViT-L | 0.108 → 0.046 | 0.154 → 0.083 |
| Depth Anything V2 | ViT-S | 0.124 → 0.055 | 0.166 → 0.097 |
| Depth Anything V2 | ViT-B | 0.120 → 0.055 | 0.156 → 0.080 |
| Depth Anything V2 | ViT-L | 0.117 → 0.046 | 0.151 → 0.075 |
| Depth Anything V3 | ViT-S | 0.146 → 0.104 | 0.179 → 0.142 |
| Depth Anything V3 | ViT-B | 0.140 → 0.093 | 0.160 → 0.132 |
| Depth Anything V3 | ViT-L | 0.114 → 0.073 | 0.153 → 0.122 |
| Depth Pro | ViT-L | 0.080 → 0.053 | 0.161 → 0.123 |
| Metric-Anything | ViT-H/16+ | 0.152 → 0.084 | 0.173 → 0.094 |
| InfiniDepth | ViT-L/16 | 0.177 → 0.113 | 0.257 → 0.159 |

</details>

### Which Stage-2 training signals help the renderer follow depth?

On the 139 held-out edits, feeding Stage-1 Composite Depth to the RGB renderer lowers the depth error of its Output Composite Result (RGB) from **0.119 to 0.108**. Adding depth-patch denoising and timestep-weighted RGB-depth consistency lowers it to **0.067** and raises PSNR to **24.0 dB**. Every row uses the same RGB objective. Rows with depth input use predicted depth at inference. [Table 7](https://arxiv.org/html/2610.09125v1#S5.T7)

| Depth input | Auxiliary supervision | AbsRel ↓ | δ₁ ↑ | RMSE ↓ | PSNR (dB) ↑ | LPIPS ↓ |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| None | None | 0.119 | 0.914 | 0.048 | 21.6 | 0.176 |
| Stage 1 | None | 0.108 | 0.931 | 0.046 | 21.9 | 0.168 |
| Stage 1 | Depth-patch denoising | 0.081 | 0.958 | 0.038 | 23.1 | 0.127 |
| Stage 1 | RGB-depth consistency (1&nbsp;−&nbsp;t) | 0.084 | 0.947 | 0.043 | 22.1 | 0.158 |
| Stage 1 | Both, uniform consistency weight | 0.075 | 0.950 | 0.041 | 22.8 | 0.135 |
| **Stage 1** | **Both, consistency weighted by 1&nbsp;−&nbsp;t** | **0.067** | **0.970** | **0.030** | **24.0** | **0.117** |

An additional analysis outside the manuscript keeps one trained renderer fixed and changes only its depth input. On the 139 held-out edits, switching from heuristic depth fusion to Stage-1 Composite Depth lowers the depth error of the renderer's Output Composite Result (RGB) from 0.07155 to 0.06738. A blank depth input gives 0.06771, and the paired interval for the predicted-versus-blank difference includes zero.

### Does Stage-2 Depth-to-RGB transfer across RGB generators?

For each generator, the pretrained and D2R-adapted versions receive the **same predicted composite depth**. On the held-out categories, adaptation reduces depth error and raises RGB PSNR for all four generators. Each cell shows the pretrained result followed by its D2R counterpart. [Table 9](https://arxiv.org/html/2610.09125v1#S5.T9)

| RGB generator | AbsRel ↓ | δ₁ ↑ | PSNR (dB) ↑ | PSNR gain |
| --- | ---: | ---: | ---: | ---: |
| SD2-Inpainting | 0.158 → 0.110 | 0.830 → 0.925 | 18.10 → 19.57 | +1.47 dB |
| SDXL-Inpainting | 0.155 → 0.105 | 0.832 → 0.930 | 18.00 → 20.13 | +2.13 dB |
| Qwen-Inpainting | 0.100 → 0.082 | 0.920 → 0.954 | 20.47 → 21.55 | +1.08 dB |
| FLUX.1-Fill | 0.088 → 0.067 | 0.942 → 0.970 | 21.97 → 24.02 | +2.05 dB |

### Does depth conditioning help editing models place the object?

On the same 139 AnyInsertion++ held-out edits, **FLUX.3-Klein** gains **3.8 dB** in PSNR and **Qwen-Image-2.1-Turbo** gains **2.4 dB** over RGB-only fine-tuning. In an in-distribution example outside those edits, both RGB-only editors remove the hand holding a cup. With the Ground-Truth Composite Depth as their depth input, both D2R editors keep the hand beneath it (revised manuscript, Fig. D8).

| Editing model | Configuration | AbsRel ↓ | δ₁ ↑ | RMSE ↓ | PSNR (dB) ↑ | LPIPS ↓ |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| FLUX.3-Klein (6B) | Released weights | 0.271 | 0.777 | 0.097 | 16.3 | 0.351 |
| FLUX.3-Klein (6B) | RGB-only fine-tuning | 0.154 | 0.878 | 0.069 | 19.3 | 0.251 |
| FLUX.3-Klein (6B) | **Depth-to-RGB** | **0.071** | **0.968** | **0.042** | **23.1** | **0.138** |
| Qwen-Image-2.1-Turbo (7B) | Released weights | 0.167 | 0.859 | 0.074 | 18.7 | 0.270 |
| Qwen-Image-2.1-Turbo (7B) | RGB-only fine-tuning | 0.129 | 0.903 | 0.057 | 20.4 | 0.198 |
| Qwen-Image-2.1-Turbo (7B) | **Depth-to-RGB** | **0.076** | **0.961** | **0.044** | **22.8** | **0.152** |

Table C6 of the revised manuscript (Appendix C.3.3) compares configurations within each editor, with the placement mask supplied as an image. The aggregate records do not specify which depth maps were used at evaluation or establish equal training budgets.

<a name="code-and-data"></a>
<a name="code-release"></a>

## 📦 Release plan

The paper was accepted to ICLR 2027. Inference will be available first, followed by training code.

☑ Publish the [project page](https://shjo-april.github.io/Depth2RGB/).<br>
☑ Post the [paper on arXiv](https://arxiv.org/abs/2610.09125).<br>
☑ Share the [Depth-to-RGB Video Presentation](#presentation) and [ladder and cat insertions](assets/hero.gif).

☐ Release the **inference code** with official trained checkpoints and our curated AnyInsertion++ dataset.<br>
&emsp;☐ Two-stage inference from the background, reference object, and placement mask to composite depth and RGB.<br>
&emsp;☐ Official checkpoints for the Stage-1 composite depth predictor and Stage-2 Depth-to-RGB renderer.<br>
&emsp;☐ AnyInsertion++ training pairs and both paired evaluation splits (287 in-distribution and 139 category-disjoint edits).

☐ Release the **training code** for the Stage-1 composite depth predictor and the Stage-2 Depth-to-RGB renderer.

## 🙏 Acknowledgements

We thank the Insert-Anything authors for creating and sharing AnyInsertion. We built AnyInsertion++ on their dataset by filtering the training pairs and preparing 426 paired evaluation cases with composite-depth targets. [Insert-Anything project](https://song-wensong.github.io/insert-anything/) · [Original AnyInsertion dataset](https://huggingface.co/datasets/WensongSong/AnyInsertion) · [AnyInsertion++ curation details](https://arxiv.org/html/2610.09125v1#A3.SS1.SSS1)

We thank the Depth Anything team for sharing the ViT-L estimator that D2R adapts to predict composite depth. We thank Black Forest Labs for FLUX.1 Fill, which we use to render RGB under that depth, and FLUX.1 Redux, which supplies the reference-image embedding. [Depth Anything V2](https://depth-anything-v2.github.io/) · [FLUX.1 Fill](https://huggingface.co/black-forest-labs/FLUX.1-Fill-dev) · [FLUX.1 Redux](https://huggingface.co/black-forest-labs/FLUX.1-Redux-dev)

We are also grateful to the researchers behind Depth Anything V1 and V3, Depth Pro, Metric-Anything, InfiniDepth, Stable Diffusion 2, SDXL, Qwen-Image, and FLUX.3-Klein for the models we used in our comparisons. [Funding acknowledgements in the paper](https://arxiv.org/html/2610.09125v1#Sx1)

## 📖 Citation

~~~bibtex
@inproceedings{jo2027d2r,
  title = {Depth-to-RGB: Repurposing a Frozen Depth Estimator for Geometry-Guided Compositing},
  author = {Jo, Sanghyun and Lim, Chae Yeon and Lee, Donghwan and Kim, Sihyun and Kim, Soo Ye and Kim, Kyungsu},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year = {2027}
}
~~~
