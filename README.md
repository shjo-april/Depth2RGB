<div align="center">

Under Review · [arXiv:2610.09125](https://arxiv.org/abs/2610.09125)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/title-dark.png"><img src="assets/readme/title.png" width="360" alt="Depth-to-RGB"></picture>

### Repurposing&nbsp;a&nbsp;Frozen&nbsp;Depth&nbsp;Estimator for&nbsp;Geometry-Guided&nbsp;Compositing

[Sanghyun&nbsp;Jo](https://shjo-april.github.io/)<sup>1,†</sup>, [Chae&nbsp;Yeon&nbsp;Lim](https://scholar.google.com/citations?user=irYxDeoAAAAJ&hl=en)<sup>1,2</sup>, [Donghwan&nbsp;Lee](https://tdrlee.github.io/)<sup>1</sup>, [Sihyun&nbsp;Kim](https://openreview.net/profile?id=~Sihyun_Kim3)<sup>1</sup>, [Soo&nbsp;Ye&nbsp;Kim](https://sites.google.com/view/sooyekim)<sup>3</sup>, [Kyungsu&nbsp;Kim](https://aibl.snu.ac.kr/pi-information)<sup>1,†</sup>

<b>† Corresponding Authors</b>&ensp;[sanghyun.jo@snu.ac.kr](mailto:sanghyun.jo@snu.ac.kr) · [kyskim@snu.ac.kr](mailto:kyskim@snu.ac.kr)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/orgs-dark.png"><img src="assets/readme/orgs.png" width="465" alt="1 Seoul National University, 2 OGQ, 3 Adobe Research"></picture>&ensp;<a href="https://aibl.snu.ac.kr/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/aibl-dark.png"><img src="assets/readme/aibl.png" width="298" alt="Artificial Intelligence &amp; Biomedicine Lab, Seoul National University"></picture></a>

**[Project&nbsp;Page](https://shjo-april.github.io/Depth2RGB/)** · **[Paper](https://arxiv.org/pdf/2610.09125)** · [arXiv](https://arxiv.org/abs/2610.09125) · [Video](#presentation) · [Code&nbsp;&amp;&nbsp;Data](#code-release)

</div>

## <a name="demo"></a>Can We Replace the Cup & Keep the Hand?

<picture><source media="(max-width: 600px)" srcset="assets/readme/cup-mobile.webp"><img src="assets/readme/cup.webp" width="100%" alt="Input Setup: a green glass cup and a background in which the blue mask covers a small cup on an open palm. RGB Only: the hand is missing. Depth-to-RGB: the Ground-Truth Composite Depth shows the fingers past the rim, and the output keeps the hand under the cup."></picture>

The mask locates the cup. Depth-to-RGB (D2R) fixes **a depth map of the completed scene** before it renders RGB, and the editor keeps the hand under the cup. This example uses the depth map of the paired target image.

**FLUX.3-Klein** · 139 Category-Disjoint Edits · AbsRel&nbsp;↓ **0.154 to 0.071** · PSNR&nbsp;↑ **19.3 to 23.1&nbsp;dB** · [Figure D8 · Table C6 (Revised Manuscript)](#editors)

<sub>The scores are Table C6 aggregates of the revised manuscript. The example above is an in-distribution case and is not among the 139 edits. The scores do not identify the evaluation depth maps or establish equal training budgets. Compare within each editor.</sub>

## <a name="method"></a>From Background Depth to Composite Depth & RGB

The reference supplies the appearance. The mask marks the placement. **Stage-1** predicts the completed scene's relative depth in one pass. **Stage-2 Depth-to-RGB** reuses that map for all 28 sampling steps.

<picture><source media="(max-width: 600px)" srcset="assets/readme/bear-mobile.webp"><img src="assets/readme/bear.webp" width="100%" alt="Reference teddy bear and placement mask. Left: Background Depth above the diagonal and the empty rock below it. Right: Stage-1 Composite Depth above the diagonal and the bear sitting on the rock below it."></picture>

The rock starts empty. The bear's head and paws appear in the predicted depth before the renderer adds the fur and shadow.

<sub>The image shows the page's default split. On the [project page](https://shjo-april.github.io/Depth2RGB/#method), drag the split or press Depth to see the paws in the predicted depth.</sub>

### How Can a Frozen Model See a Missing Object?

During training, **depth injectors** learn to move background features toward the features of a paired photo. The same frozen decoder can then read the dog and the sand as one scene.

<sub>At inference, the paired photo is unnecessary. Only the background, reference and mask are given.</sub>

<picture><source media="(max-width: 600px)" srcset="assets/readme/learn-mobile.webp"><img src="assets/readme/learn.webp" width="678" alt="Paired example: the placement mask on the sand and the paired photograph of the reclining dog. Same frozen decoder: without injectors it shows the beach alone; with D2R it produces the shape of the dog on the sand."></picture>

<details open>
<summary><b>Architecture &amp; Supervision</b></summary>

#### Learning from a Paired Photograph

At each encoder readout, the injector attends to the background and reference, using the placement mask to guide a residual correction across the full token grid. Training matches these features to the frozen encoder's features of the paired photograph.

<p align="center">F<sub>corrected</sub> = F<sub>background</sub> + ΔF<sub>injector</sub></p>

#### Training the RGB Renderer

The renderer sees the masked background, the reference and either predicted or paired depth during training. Depth denoising and an RGB-depth consistency loss teach it to use the map. Only LoRA weights change in the denoiser.

<a href="https://shjo-april.github.io/Depth2RGB/static/images/method-overview.png"><img src="assets/readme/method-overview.webp" width="560" alt="Two-stage architecture showing feature supervision in the encoder and the fixed depth patch in the rendering canvas"></a>

<sub>Figure 2 · [View Full Architecture](https://shjo-april.github.io/Depth2RGB/static/images/method-overview.png)</sub>

</details>

## <a name="analysis"></a>What Changes Outside the Mask?

In the paired target, background nearer than the refrigerator shifts nearer and background farther than it shifts farther. The shifts are in aligned **relative depth**, not physical motion.

<picture><source media="(max-width: 600px)" srcset="assets/readme/relative-mobile.webp"><img src="assets/readme/relative.webp" width="100%" alt="Refrigerator insertion. Depth change maps: the diffusion baseline leaves both marked points at 0.00000; D2R gives N +0.02590 and F −0.04021; the paired target gives N +0.04354 and F −0.05014."></picture>

### Diffusion · Generating a Depth Crop

Our diffusion depth baseline uses FLUX.1-Fill with Redux to denoise a depth crop over **28 steps**. Blending it into the input depth leaves the two measured background points almost unchanged.

### Non-Diffusion · Correcting Scene Features

Feature correction lets the frozen decoder re-read the whole scene in **one pass**. D2R recovers the direction of both shifts here, though it underestimates their magnitude.

<sub>Only 7 of 128 eligible edits had opposite mean shifts above 0.02 in both regions. In this example the crop-and-composite design leaves the surroundings at their input depth.</sub>

<details open>
<summary><b>How Were These Changes Measured?</b></summary>
<br>

AnyInsertion++ case add@object_refrigerator_0002693 (category-disjoint split). Depth Anything V2 ViT-L estimates the target from the paired photograph. Scale and shift are fitted on alternating blocks of the outer background. Changes are evaluated on the other blocks. Each marked point averages a 9 × 9 patch. Both FLUX changes round to zero at five decimals. This measurement is an additional analysis and is not part of the manuscript.

| Region | FLUX | D2R | Paired Target |
|:--|:-:|:-:|:-:|
| Nearer | 0.00000 | +0.02542 | +0.04278 |
| Farther | 0.00000 | −0.02279 | −0.03814 |

<sub>Mean Background Depth Change by Position Relative to the Refrigerator</sub>

The case was selected from the seven using the paired target alone. The diffusion maps shown here and in the fork and frame comparisons come from a separate run of the diffusion baseline on the same edits (category-disjoint full-frame AbsRel 0.18234). Table C5 of the revised manuscript reports the benchmark run.

</details>

<details open>
<summary><b>Depth Comparisons · Fork &amp; Picture Frame</b></summary>
<br>

The fork lies nearly flat. FLUX.1-Fill + Redux pulls its handle toward the camera and exaggerates the front edge of the picture frame. Each row shares a color scale. Object AbsRel measures error inside the object.

<picture><source media="(max-width: 600px)" srcset="assets/readme/fork-frame-mobile.webp"><img src="assets/readme/fork-frame.webp" width="100%" alt="Fork on a Tabletop and Picture Frame on a Shelf. Object AbsRel of the diffusion depth is 0.89273 and 0.49722; Stage-1 Composite Depth gives 0.03378 and 0.09443."></picture>

</details>

## <a name="sampling"></a>When Does the Pose Take Shape?

With **FLUX.1-Fill + Redux**, joint denoising changes the dog's depth as it draws the fur. Stage 2 of D2R receives the depth of the paired photograph, a reclining pose, and keeps the **same depth map** through every RGB step.

<picture><source media="(max-width: 600px)" srcset="assets/readme/sampling-mobile.webp"><img src="assets/readme/sampling.webp" width="100%" alt="Joint denoising: the depth changes with RGB and the chest is lifted off the sand. Stage-2 Depth-to-RGB: the Ground-Truth Composite Depth stays fixed and the chest rests on the sand."></picture>

<sub>Figure C2 of the Revised Manuscript (Figure C1 of arXiv v1) · The last of six one-step estimates from a 28-step run (t = 0.00). The [project page](https://shjo-april.github.io/Depth2RGB/#sampling) replays all six. [Compare All Five Geometry Strategies](#geometry)</sub>

On 139 unseen-category edits, foreground AbsRel measured on the final RGB falls **37%**, from **0.081** with joint denoising to **0.051** with fixed depth. Background error falls from **0.075** to **0.068**. Both rows are complete implementations and differ in more than conditioning time. The trajectory above uses ground-truth composite depth, while Table C7 evaluates D2R with Stage-1 predicted depth.

<sub>Table C7 of the Revised Manuscript</sub>

## <a name="results"></a>Results on AnyInsertion++

We test **287 in-distribution (ID) edits** and **139 edits from held-out categories (OOD)**. Lower absolute relative depth error (AbsRel) means closer agreement with the paired scene. Figure and table numbers follow the revised manuscript, which is not on arXiv yet.

[Stage-1](#stage1) · [Stage-2](#stage2) · [Backbones](#transfer) · [Cost](#cost) · [15 Baselines](#benchmarks)

### <a name="stage1"></a>Stage-1 Composite Depth

How accurately can we predict the completed scene's depth **before rendering RGB**?

#### <a name="predictors"></a>Diffusion vs. Non-Diffusion

**56.8%** lower OOD AbsRel

D2R reduces error from **0.1740** with fine-tuned FLUX.1-Fill to **0.0751**. It predicts the whole map in **one pass**. The diffusion baseline takes 28 steps to denoise a depth crop.

<table>
<thead><tr><th align="left">Predictor</th><th>Inference</th><th>ID AbsRel&nbsp;↓</th><th>OOD AbsRel&nbsp;↓</th></tr></thead>
<tbody>
<tr><th colspan="4" align="left">Diffusion · FLUX.1-Fill + Redux</th></tr>
<tr><td>Pretrained</td><td align="center">28 Steps</td><td align="center">0.1262</td><td align="center">0.1792</td></tr>
<tr><td>Fine-Tuned</td><td align="center">28 Steps</td><td align="center">0.1067</td><td align="center">0.1740</td></tr>
<tr><th colspan="4" align="left">Non-Diffusion · Depth Anything V2 ViT-L</th></tr>
<tr><td>Frozen Estimator</td><td align="center">1 Pass</td><td align="center">0.1168</td><td align="center">0.1506</td></tr>
<tr><td><b>+ D2R</b></td><td align="center"><b>1 Pass</b></td><td align="center"><b>0.0462</b></td><td align="center"><b>0.0751</b></td></tr>
</tbody>
</table>

<sub>Full-Frame Depth Error · Table C5. Both trained predictors use the same pairs for 50K updates. Their architectures, inputs and training objectives differ.</sub>

#### <a name="supervision"></a>Decoded Depth vs. Encoder Features

**26.6%** lower OOD AbsRel

We train the same injector to match either the decoder's final depth map or the paired scene's **encoder features**. The feature target gives the lower error.

| Training Target | Decoder Backprop | ID AbsRel&nbsp;↓ | OOD AbsRel&nbsp;↓ |
|:--|:-:|:-:|:-:|
| Decoded Depth | Yes | 0.06369 | 0.10228 |
| **Encoder Features** | **No** | **0.04620** | **0.07507** |

<sub>Frozen Depth Anything V2 ViT-L · Table 5 (Revised Manuscript). Only the training target changes. Both runs use the same injector, data, seed and 50K updates. Feature supervision skips the backward pass through the frozen decoder.</sub>

### <a name="stage2"></a>Stage-2 Depth-to-RGB

**FLUX.1-Fill + Redux** · 28 RGB sampling steps. We measure AbsRel on depth re-estimated from the final RGB. Higher PSNR means a closer match to the paired photograph.

#### <a name="controls"></a>Two FLUX.1-Fill Baselines

**43.7%** lower OOD AbsRel

Against **RGB-only fine-tuning**, D2R cuts AbsRel from 0.119 to 0.067 and gains **2.4&nbsp;dB** in PSNR.

With **the same Stage-1 map** on both sides, adaptation adds **2.05&nbsp;dB** over pretrained FLUX.1-Fill.

<table>
<thead><tr><th align="left">Model</th><th>Depth Input</th><th>AbsRel&nbsp;↓</th><th>PSNR (dB)&nbsp;↑</th></tr></thead>
<tbody>
<tr><th colspan="4" align="left">RGB-Only Baseline · Table 6</th></tr>
<tr><td>Insert-Anything*</td><td align="center">Empty Patch</td><td align="center">0.119</td><td align="center">21.6</td></tr>
<tr><td><b>+ D2R</b></td><td align="center"><b>Stage-1 Map</b></td><td align="center"><b>0.067</b></td><td align="center"><b>24.0</b></td></tr>
<tr><th colspan="4" align="left">Pretrained Baseline · Table 9</th></tr>
<tr><td>Pretrained</td><td align="center">Stage-1 Map</td><td align="center">0.088</td><td align="center">21.97</td></tr>
<tr><td><b>+ D2R</b></td><td align="center"><b>Stage-1 Map</b></td><td align="center"><b>0.067</b></td><td align="center"><b>24.02</b></td></tr>
</tbody>
</table>

<sub>FLUX.1-Fill · 139 Category-Disjoint Edits. * We retrained Insert-Anything on AnyInsertion++ with an empty depth patch. Tables 6 and 9 report the same D2R PSNR at different precision.</sub>

#### <a name="geometry"></a>Joint Denoising vs. Fixed Depth

Joint denoising starts with background depth and updates geometry as RGB emerges. **Fixing the Stage-1 map** before sampling improves OOD PSNR by **1.8&nbsp;dB** over joint denoising. Both rows are complete implementations and differ in more than conditioning time. [Compare the Sampling Steps](#sampling)

<table>
<thead>
<tr><th rowspan="2" align="left">Geometry Strategy</th><th colspan="2">ID</th><th colspan="2">OOD</th></tr>
<tr><th>AbsRel&nbsp;↓</th><th>PSNR&nbsp;↑</th><th>AbsRel&nbsp;↓</th><th>PSNR&nbsp;↑</th></tr>
</thead>
<tbody>
<tr><td>RGB Only (Insert-Anything*)</td><td align="center">0.062</td><td align="center">21.2</td><td align="center">0.119</td><td align="center">21.6</td></tr>
<tr><td>Heuristic Depth Fusion</td><td align="center">0.076</td><td align="center">18.9</td><td align="center">0.098</td><td align="center">20.3</td></tr>
<tr><td>Latent Optimization</td><td align="center">0.139</td><td align="center">17.3</td><td align="center">0.224</td><td align="center">16.9</td></tr>
<tr><td>Joint Denoising</td><td align="center">0.065</td><td align="center">20.9</td><td align="center">0.080</td><td align="center">22.2</td></tr>
<tr><td><b>Fixed Depth (+ D2R)</b></td><td align="center"><b>0.048</b></td><td align="center"><b>22.2</b></td><td align="center"><b>0.067</b></td><td align="center"><b>24.0</b></td></tr>
</tbody>
</table>

<sub>FLUX.1-Fill · 28 RGB Steps · PSNR in dB · Table 6</sub>

#### <a name="training"></a>Depth Input & Training Signals

The depth input alone raises PSNR by **0.3&nbsp;dB**. Training FLUX.1-Fill to denoise the depth patch and keep RGB consistent with depth brings the total gain to **2.4&nbsp;dB**.

<sub>All six runs use the RGB loss and the same training data. Only the first run omits the depth input.</sub>

| Training Setup | AbsRel&nbsp;↓ | PSNR (dB)&nbsp;↑ | LPIPS&nbsp;↓ |
|:--|:-:|:-:|:-:|
| RGB Only | 0.119 | 21.6 | 0.176 |
| Depth Input Only | 0.108 | 21.9 | 0.168 |
| Depth Input + Denoising | 0.081 | 23.1 | 0.127 |
| Depth Input + Weighted Consistency | 0.084 | 22.1 | 0.158 |
| Both Losses · Uniform Consistency | 0.075 | 22.8 | 0.135 |
| **Both Losses · Weighted Consistency (+ D2R)** | **0.067** | **24.0** | **0.117** |

<sub>FLUX.1-Fill · 139 Category-Disjoint Edits · Table 7. The two auxiliary losses are depth denoising and RGB-depth consistency. The weighted version scales consistency by (1&nbsp;−&nbsp;t) at timestep t.</sub>

#### <a name="contact"></a>Contact & Occlusion

Compared with Insert-Anything*, D2R lowers depth error on **103 of 139** held-out edits. There are 4 ties and 32 baseline wins.

| Scene Tag | RGB Only | +&nbsp;D2R | Reduction |
|:--|:-:|:-:|:-:|
| Multi-Object (52) | 0.149 | **0.080** | **46%** |
| Contact (27) | 0.224 | **0.073** | **67%** |
| Occlusion (25) | 0.168 | **0.065** | **61%** |

<sub>FLUX.1-Fill · Full-Frame AbsRel ↓ by Scene Tag · Table C10 (Revised Manuscript). The tags describe the scene. Each score measures error across the entire image.</sub>

### <a name="transfer"></a>Backbone-Agnostic Design

Stage-1 and Stage-2 communicate through a **composite depth map**. We can change the estimator or renderer independently and train an adapter for each backbone.

#### <a name="backbones"></a>Stage-1 · Depth Estimators

**12/12** configurations improve

Adding an injector lowers depth error on **both splits** across six estimator families. Relative reductions range from **18% to 50%** on held-out categories.

Compare each frozen estimator with its own **+&nbsp;D2R** result. Each estimator also supplies its own target depth for the paired photograph.

<table>
<thead>
<tr><th rowspan="2" align="left">Depth Estimator</th><th rowspan="2" align="left">Encoder</th><th colspan="2">ID</th><th colspan="2">OOD</th></tr>
<tr><th>Frozen</th><th>+&nbsp;D2R</th><th>Frozen</th><th>+&nbsp;D2R</th></tr>
</thead>
<tbody>
<tr><td rowspan="3">Depth Anything V1</td><td>ViT-S</td><td align="center">0.126</td><td align="center"><b>0.056</b></td><td align="center">0.183</td><td align="center"><b>0.100</b></td></tr>
<tr><td>ViT-B</td><td align="center">0.119</td><td align="center"><b>0.049</b></td><td align="center">0.174</td><td align="center"><b>0.088</b></td></tr>
<tr><td>ViT-L</td><td align="center">0.108</td><td align="center"><b>0.046</b></td><td align="center">0.154</td><td align="center"><b>0.083</b></td></tr>
<tr><td rowspan="3">Depth Anything V2</td><td>ViT-S</td><td align="center">0.124</td><td align="center"><b>0.055</b></td><td align="center">0.166</td><td align="center"><b>0.097</b></td></tr>
<tr><td>ViT-B</td><td align="center">0.120</td><td align="center"><b>0.055</b></td><td align="center">0.156</td><td align="center"><b>0.080</b></td></tr>
<tr><td>ViT-L</td><td align="center">0.117</td><td align="center"><b>0.046</b></td><td align="center">0.151</td><td align="center"><b>0.075</b></td></tr>
<tr><td rowspan="3">Depth Anything V3</td><td>ViT-S</td><td align="center">0.146</td><td align="center"><b>0.104</b></td><td align="center">0.179</td><td align="center"><b>0.142</b></td></tr>
<tr><td>ViT-B</td><td align="center">0.140</td><td align="center"><b>0.093</b></td><td align="center">0.160</td><td align="center"><b>0.132</b></td></tr>
<tr><td>ViT-L</td><td align="center">0.114</td><td align="center"><b>0.073</b></td><td align="center">0.153</td><td align="center"><b>0.122</b></td></tr>
<tr><td>Depth Pro</td><td>ViT-L</td><td align="center">0.080</td><td align="center"><b>0.053</b></td><td align="center">0.161</td><td align="center"><b>0.123</b></td></tr>
<tr><td>Metric-Anything</td><td>ViT-H/16+</td><td align="center">0.152</td><td align="center"><b>0.084</b></td><td align="center">0.173</td><td align="center"><b>0.094</b></td></tr>
<tr><td>InfiniDepth</td><td>ViT-L/16</td><td align="center">0.177</td><td align="center"><b>0.113</b></td><td align="center">0.257</td><td align="center"><b>0.159</b></td></tr>
</tbody>
</table>

<sub>Frozen vs. Adapted · Stage-1 AbsRel ↓ · Table C4. Each injector trains for 50K updates. Batch size is 2 for Depth Pro, 1 for Metric-Anything and 24 for the others.</sub>

#### <a name="generators"></a>Stage-2 · RGB Generators

**4/4** generators improve

Each pretrained generator and its adapted version receive the **same Stage-1 map**. Adapting each pretrained generator lowers OOD AbsRel by **18% to 32%** and raises PSNR by **1.08 to 2.13&nbsp;dB**.

<table>
<thead>
<tr><th rowspan="2" align="left">RGB Generator</th><th colspan="2">AbsRel&nbsp;↓</th><th colspan="2">PSNR (dB)&nbsp;↑</th></tr>
<tr><th>Pretrained</th><th>+&nbsp;D2R</th><th>Pretrained</th><th>+&nbsp;D2R</th></tr>
</thead>
<tbody>
<tr><td>SD2-Inpainting</td><td align="center">0.158</td><td align="center"><b>0.110</b></td><td align="center">18.10</td><td align="center"><b>19.57</b></td></tr>
<tr><td>SDXL-Inpainting</td><td align="center">0.155</td><td align="center"><b>0.105</b></td><td align="center">18.00</td><td align="center"><b>20.13</b></td></tr>
<tr><td>Qwen-Inpainting</td><td align="center">0.100</td><td align="center"><b>0.082</b></td><td align="center">20.47</td><td align="center"><b>21.55</b></td></tr>
<tr><td>FLUX.1-Fill</td><td align="center">0.088</td><td align="center"><b>0.067</b></td><td align="center">21.97</td><td align="center"><b>24.02</b></td></tr>
</tbody>
</table>

<sub>RGB Rendering · 139 Category-Disjoint Edits · Table 9</sub>

#### <a name="editors"></a>Stage-2 · Image Editors

<picture><source media="(max-width: 600px)" srcset="assets/readme/editors-mobile.webp"><img src="assets/readme/editors.webp" width="349" alt="FLUX.3-Klein and Qwen-Image-2.1-Turbo, each pretrained, with RGB-only fine-tuning and with D2R. Only the D2R outputs keep the hand under the cup inside the placement."></picture>

In this example, RGB-only fine-tuning removes the hand. With **the target depth map**, both editors keep it under the cup. In Table C6, PSNR rises by **3.8&nbsp;dB** on FLUX.3-Klein and **2.4&nbsp;dB** on Qwen-Image-2.1-Turbo.

<table>
<thead><tr><th align="left">Image Editor</th><th align="left">Training</th><th>AbsRel&nbsp;↓</th><th>PSNR (dB)&nbsp;↑</th><th>LPIPS&nbsp;↓</th></tr></thead>
<tbody>
<tr><td rowspan="3">FLUX.3-Klein</td><td>Pretrained</td><td align="center">0.271</td><td align="center">16.3</td><td align="center">0.351</td></tr>
<tr><td>RGB Only</td><td align="center">0.154</td><td align="center">19.3</td><td align="center">0.251</td></tr>
<tr><td><b>+ D2R</b></td><td align="center"><b>0.071</b></td><td align="center"><b>23.1</b></td><td align="center"><b>0.138</b></td></tr>
<tr><td rowspan="3">Qwen-Image-2.1-Turbo</td><td>Pretrained</td><td align="center">0.167</td><td align="center">18.7</td><td align="center">0.270</td></tr>
<tr><td>RGB Only</td><td align="center">0.129</td><td align="center">20.4</td><td align="center">0.198</td></tr>
<tr><td><b>+ D2R</b></td><td align="center"><b>0.076</b></td><td align="center"><b>22.8</b></td><td align="center"><b>0.152</b></td></tr>
</tbody>
</table>

<sub>139 Category-Disjoint Edits · Table C6 (Revised Manuscript). [Figure D8](#demo) marks boundary or scene errors in **red** and preserved placement in **green**. The Table C6 scores do not identify the evaluation depth maps or establish equal training budgets. Compare within each editor.</sub>

### <a name="practical"></a>Runtime & Mask Sensitivity

#### <a name="cost"></a>Computational Cost

**56.5&nbsp;ms** per Stage-1 map

One depth prediction takes **0.25%** of the time FLUX.1-Fill spends rendering RGB. Stage-1 peaks at **5.21&nbsp;GB**.

<sub>The frozen estimator alone takes 25.8&nbsp;ms. RGB timings below measure Stage-2. The diffusion depth baseline has no separate timing here.</sub>

| Renderer | Canvas | Stage-2 Time | Both Stages | Stage-2 VRAM |
|:--|:-:|:-:|:-:|:-:|
| SD2-Inpainting | 512 × 768 | 0.81 s | 0.87 s | 4.39&nbsp;GB |
| SDXL-Inpainting | 1024 × 1536 | 2.32 s | 2.38 s | 13.16&nbsp;GB |
| Qwen-Inpainting | 768 × 1152 | 14.24 s | 14.30 s | 65.93&nbsp;GB |
| **FLUX.1-Fill** | **1024 × 1536** | **22.34 s** | **22.40 s** | **38.50&nbsp;GB** |

<sub>RTX PRO 6000 · 28 RGB Steps · Table B4. Batch size 1, one held-out example, median of five runs after one warm-up. Timings exclude disk I/O. Each component ran separately. Stage-1 uses 518 × 518 inputs.</sub>

#### <a name="limits"></a>What If the Mask Is Coarse?

With a bounding box, the model must infer the object's outline as well as its depth. D2R's error rises from **0.067 to 0.115**.

| Placement Input | RGB Only | +&nbsp;D2R |
|:--|:-:|:-:|
| Silhouette Mask | 0.133 | **0.067** |
| Bounding Box | 0.237 | **0.115** |

<sub>FLUX.1-Fill · OOD AbsRel ↓ · Figure C4 (Revised Manuscript). The RGB-only values come from the mask-sensitivity run of Figure C4. With the silhouette, that run scores 0.133, against 0.119 in Table 3.</sub>

<sub>Figure and table numbers, and the Table 5 values, follow the revised manuscript, which is not on arXiv yet. The linked arXiv v1 numbers its appendix differently and has no Table C10 or Figures C2, C4, D7 and D8. All depth targets come from an estimator applied to the paired scene.</sub>

## <a name="gallery"></a>Composites in Photos & Illustrations

Blue marks the placement mask. The green outline locates the same region in the rendered composite.

### Printed T-Shirt

The print bends with the torso.

<sub>AnyInsertion++</sub>

<picture><source media="(max-width: 600px)" srcset="assets/readme/gallery-shirt-mobile.webp"><img src="assets/readme/gallery-shirt.webp" width="861" alt="Printed T-Shirt. Reference Object (RGB), Input Background (RGB) + Mask, Ground-Truth Composite Depth and Output Composite Result (RGB)."></picture>

### Car on a Path

The tires meet the painted path.

<sub>AIComposer</sub>

<picture><source media="(max-width: 600px)" srcset="assets/readme/gallery-car-mobile.webp"><img src="assets/readme/gallery-car.webp" width="861" alt="Car on a Path. Reference Object (RGB), Input Background (RGB) + Mask, Stage-1 Composite Depth and Output Composite Result (RGB)."></picture>

### Cat in Ink

The cat stands on the open ground beneath the trees.

<sub>AIComposer</sub>

<picture><source media="(max-width: 600px)" srcset="assets/readme/gallery-cat-mobile.webp"><img src="assets/readme/gallery-cat.webp" width="861" alt="Cat in Ink. Reference Object (RGB), Input Background (RGB) + Mask, Stage-1 Composite Depth and Output Composite Result (RGB)."></picture>

## <a name="application"></a>One Reference, Two Lighting Conditions

The same dog appears darker on the table and brighter on the floor. The RGB-only baseline extends beyond the box and keeps the fur bright on the dark table.

<picture><source media="(max-width: 600px)" srcset="assets/readme/lighting-mobile.webp"><img src="assets/readme/lighting.webp" width="100%" alt="One reference dog placed on a dark table and on a bright floor, with the RGB-only baseline and D2R for each placement."></picture>

<sub>ComplexCompo · Two placements in one scene. Depth guidance does not replace harmonization (Figure D7 of the revised manuscript). [Full Figure D7](https://shjo-april.github.io/Depth2RGB/static/application/figure-d7.jpg)</sub>

## <a name="presentation"></a><a name="-depth-to-rgb-video-presentation"></a>Depth-to-RGB Video Presentation

Watch the ladder rungs and the cat's pose appear in depth before the RGB image takes shape.

https://github.com/user-attachments/assets/603fc721-07ce-4715-8c9d-075a1ca44a2d

0:00 Ladder Insertion · 0:12 Cat Insertion · 0:24 Experiments · [MP4](media/depth-to-rgb.mp4) · [English Captions](media/english.vtt)

## <a name="benchmarks"></a>Comparison with 15 Baselines

Our AnyInsertion++ retains 52,918 curated training pairs from AnyInsertion. Its category-disjoint test split holds out 21 object tags. The asterisk marks Insert-Anything retrained on these data. PSNR is in dB. We align the depth estimates on the background before measuring error. The target-depth row uses the completed scene as an oracle. [Stage-1 & Stage-2 Results](#results)

<sub>AnyInsertion++ · Category-Disjoint · 139 Edits · Table 3</sub>

| Method | Backbone | AbsRel&nbsp;↓ | δ<sub>1</sub>&nbsp;↑ | RMSE&nbsp;↓ | PSNR&nbsp;↑ | LPIPS&nbsp;↓ | CLIP&#8209;I&nbsp;↑ | DINO&#8209;I&nbsp;↑ |
|:--|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Paint-by-Example <sub>[CVPR'23]</sub> | SD1.5 | 0.136 | 0.871 | 0.074 | 17.6 | 0.258 | 0.676 | 0.401 |
| TF-ICON <sub>[ICCV'23]</sub> | SD2.1 | 0.382 | 0.633 | 0.135 | 16.9 | 0.366 | 0.542 | 0.217 |
| AnyDoor <sub>[CVPR'24]</sub> | SD2.1 | 0.258 | 0.752 | 0.096 | 17.2 | 0.308 | 0.714 | 0.503 |
| MimicBrush <sub>[NeurIPS'24]</sub> | SD1.5 | 0.090 | 0.926 | 0.049 | 20.2 | 0.174 | 0.795 | 0.669 |
| BIFRÖST <sub>[NeurIPS'24]</sub> | SD2.1 | 0.120 | 0.905 | 0.052 | 19.4 | 0.243 | 0.731 | 0.565 |
| DreamFuse <sub>[ICCV'25]</sub> | FLUX.1 | 0.227 | 0.799 | 0.089 | 17.3 | 0.301 | 0.746 | 0.675 |
| UniCombine <sub>[ICCV'25]</sub> | FLUX.1 | 0.190 | 0.839 | 0.079 | 19.3 | 0.226 | 0.796 | 0.764 |
| Personalize-Anything <sub>[AAAI'26]</sub> | FLUX.1 | 0.188 | 0.830 | 0.074 | 19.7 | 0.322 | 0.704 | 0.602 |
| Insert-Anything* <sub>[AAAI'26]</sub> | FLUX.1 | 0.119 | 0.914 | 0.048 | 21.6 | 0.176 | 0.863 | 0.887 |
| SHINE <sub>[ICLR'26]</sub> | FLUX.1 | 0.218 | 0.827 | 0.088 | 17.5 | 0.295 | 0.647 | 0.443 |
| HiFi-Inpaint <sub>[CVPR'26]</sub> | FLUX.1 | 0.133 | 0.893 | 0.067 | 18.7 | 0.235 | 0.746 | 0.665 |
| DIRECT <sub>[ICML'26]</sub> | FLUX.1 | 0.137 | 0.877 | 0.073 | 19.4 | 0.221 | 0.828 | 0.749 |
| GPT-Image-1 <sub>[Tested&nbsp;2026-08]</sub> | Proprietary | 0.492 | 0.591 | 0.149 | 13.2 | 0.511 | 0.786 | 0.782 |
| GPT-Image-2 <sub>[Tested&nbsp;2026-08]</sub> | Proprietary | 0.300 | 0.735 | 0.116 | 14.8 | 0.407 | 0.902 | 0.912 |
| Nano Banana 2 <sub>[Tested&nbsp;2026-08]</sub> | Proprietary | 0.237 | 0.812 | 0.091 | 16.5 | 0.328 | 0.922 | 0.905 |
| **D2R** | **FLUX.1** | **0.067** | **0.970** | **0.030** | **24.0** | **0.117** | **0.923** | **0.916** |
| D2R with Target Depth | FLUX.1 | 0.059 | 0.977 | 0.024 | 24.8 | 0.108 | 0.927 | 0.929 |

<sub>AnyInsertion++ · In-Distribution · 287 Edits · Table 2</sub>

| Method | Backbone | AbsRel&nbsp;↓ | δ<sub>1</sub>&nbsp;↑ | RMSE&nbsp;↓ | PSNR&nbsp;↑ | LPIPS&nbsp;↓ | CLIP&#8209;I&nbsp;↑ | DINO&#8209;I&nbsp;↑ |
|:--|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Paint-by-Example <sub>[CVPR'23]</sub> | SD1.5 | 0.112 | 0.885 | 0.085 | 17.7 | 0.305 | 0.682 | 0.427 |
| TF-ICON <sub>[ICCV'23]</sub> | SD2.1 | 0.205 | 0.779 | 0.118 | 17.2 | 0.414 | 0.545 | 0.262 |
| AnyDoor <sub>[CVPR'24]</sub> | SD2.1 | 0.173 | 0.841 | 0.091 | 17.5 | 0.370 | 0.770 | 0.634 |
| MimicBrush <sub>[NeurIPS'24]</sub> | SD1.5 | 0.066 | 0.950 | 0.048 | 19.5 | 0.218 | 0.771 | 0.623 |
| BIFRÖST <sub>[NeurIPS'24]</sub> | SD2.1 | 0.099 | 0.911 | 0.056 | 19.4 | 0.314 | 0.764 | 0.649 |
| DreamFuse <sub>[ICCV'25]</sub> | FLUX.1 | 0.127 | 0.887 | 0.077 | 17.8 | 0.334 | 0.738 | 0.612 |
| UniCombine <sub>[ICCV'25]</sub> | FLUX.1 | 0.073 | 0.950 | 0.046 | 17.6 | 0.289 | 0.754 | 0.654 |
| Personalize-Anything <sub>[AAAI'26]</sub> | FLUX.1 | 0.177 | 0.835 | 0.104 | 17.5 | 0.459 | 0.706 | 0.554 |
| Insert-Anything* <sub>[AAAI'26]</sub> | FLUX.1 | 0.062 | 0.963 | 0.036 | 21.2 | 0.213 | 0.887 | 0.909 |
| SHINE <sub>[ICLR'26]</sub> | FLUX.1 | 0.162 | 0.840 | 0.092 | 17.2 | 0.331 | 0.652 | 0.493 |
| HiFi-Inpaint <sub>[CVPR'26]</sub> | FLUX.1 | 0.104 | 0.905 | 0.076 | 19.0 | 0.262 | 0.757 | 0.661 |
| DIRECT <sub>[ICML'26]</sub> | FLUX.1 | 0.088 | 0.922 | 0.069 | 19.4 | 0.249 | 0.832 | 0.759 |
| GPT-Image-1 <sub>[Tested&nbsp;2026-08]</sub> | Proprietary | 0.468 | 0.568 | 0.162 | 12.6 | 0.607 | 0.765 | 0.767 |
| GPT-Image-2 <sub>[Tested&nbsp;2026-08]</sub> | Proprietary | 0.206 | 0.796 | 0.113 | 15.0 | 0.432 | 0.872 | 0.888 |
| Nano Banana 2 <sub>[Tested&nbsp;2026-08]</sub> | Proprietary | 0.175 | 0.844 | 0.094 | 16.1 | 0.365 | 0.901 | 0.874 |
| **D2R** | **FLUX.1** | **0.048** | **0.978** | **0.028** | **22.2** | **0.172** | **0.927** | **0.931** |
| D2R with Target Depth | FLUX.1 | 0.044 | 0.982 | 0.023 | 22.7 | 0.167 | 0.931 | 0.938 |

## <a name="release"></a><a name="code-and-data"></a><a name="code-release"></a><a name="-release-plan"></a>Code & Data

Inference code, checkpoints for both stages and AnyInsertion++ are planned first. Training code will follow.

- [x] Publish the [project page](https://shjo-april.github.io/Depth2RGB/).
- [x] Post the [paper on arXiv](https://arxiv.org/abs/2610.09125).
- [x] Share the [Depth-to-RGB Video Presentation](#presentation) and [ladder and cat insertions](assets/hero.gif).
- [ ] Release the **inference code** with official trained checkpoints and our curated AnyInsertion++ dataset.
  - [ ] Two-stage inference from the background, reference object, and placement mask to composite depth and RGB.
  - [ ] Official checkpoints for the Stage-1 composite depth predictor and Stage-2 Depth-to-RGB renderer.
  - [ ] AnyInsertion++ training pairs and both paired evaluation splits (287 in-distribution and 139 category-disjoint edits).
- [ ] Release the **training code** for the Stage-1 composite depth predictor and the Stage-2 Depth-to-RGB renderer.

## <a name="bibtex"></a><a name="-citation"></a>Citation

```bibtex
@article{jo2026d2r,
  title   = {Depth-to-RGB: Repurposing a Frozen Depth Estimator for Geometry-Guided Compositing},
  author  = {Jo, Sanghyun and Lim, Chae Yeon and Lee, Donghwan and Kim, Sihyun and Kim, Soo Ye and Kim, Kyungsu},
  journal = {arXiv preprint arXiv:2610.09125},
  year    = {2026}
}
```

## <a name="-acknowledgements"></a>Acknowledgements

We thank the [Insert-Anything](https://song-wensong.github.io/insert-anything/) authors for sharing AnyInsertion, the basis of AnyInsertion++. We thank the [Depth Anything](https://depth-anything-v2.github.io/) team, [Black Forest Labs](https://huggingface.co/black-forest-labs/FLUX.1-Fill-dev), and the researchers who shared the depth estimators and image diffusion models evaluated in this work.

[Original AnyInsertion dataset](https://huggingface.co/datasets/WensongSong/AnyInsertion) · [AnyInsertion++ curation details](https://arxiv.org/html/2610.09125v1#A3.SS1.SSS1) · [FLUX.1 Redux](https://huggingface.co/black-forest-labs/FLUX.1-Redux-dev) · [Funding acknowledgements in the paper](https://arxiv.org/html/2610.09125v1#Sx1)
