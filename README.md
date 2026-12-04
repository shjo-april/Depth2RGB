# Depth-to-RGB

**Repurposing a Frozen Depth Estimator for Geometry-Guided Compositing**

[📄 Paper (PDF)](https://arxiv.org/pdf/2610.09125) · [🌐 Project page](https://shjo-april.github.io/Depth2RGB/) · [🎬 Presentation (71 s)](media/depth-to-rgb.mp4) · [📦 Code release](#code-release)

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="assets/cover-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/cover.png">
  <source media="(max-width: 600px)" srcset="assets/cover-mobile.gif">
  <img src="assets/cover.gif" width="1336" alt="From Background Depth to Composite Depth &amp; RGB. A reclining cat appears in the Stage-1 Composite Depth. This map stays visible through 28 RGB estimates and the Output Composite Result (RGB).">
</picture>

The reference cat is standing. D2R predicts **how the depth encoder would represent the completed scene**. Watch the ears and extended foreleg appear in the Stage-1 Composite Depth. That map stays fixed while the 28 recorded RGB estimates resolve the eyes and fur.

[Sanghyun Jo](https://shjo-april.github.io/)<sup>1,2,†</sup>, Chae Yeon Lim<sup>1,2</sup>, [Donghwan Lee](https://tdrlee.github.io/)<sup>1</sup>, Sihyun Kim<sup>1</sup>, [Soo Ye Kim](https://sites.google.com/view/sooyekim)<sup>3</sup>, [Kyungsu Kim](https://aibl.snu.ac.kr/pi-information)<sup>1,†</sup><br>
<sup>†</sup> Corresponding authors

<sup>1</sup> <img src="assets/logos/snu.png" height="32" alt=""> Seoul National University &nbsp; · &nbsp; <sup>2</sup> <img src="assets/logos/ogq.png" height="21" alt="OGQ"> &nbsp; · &nbsp; <sup>3</sup> <img src="assets/logos/adobe.png" height="21" alt="Adobe"> Research

## 🔍 From Background Depth to Composite Depth & RGB

Stage 1 uses the reference object and placement mask to correct the frozen encoder's features for the Input Background (RGB). Its training target is the encoder output for the paired completed photograph. At inference, the frozen decoder produces the Stage-1 Composite Depth in one pass. Stage 2 keeps that map fixed to generate the Output Composite Result (RGB).

<details>
<summary><strong>Play both recorded insertions (24 s)</strong> · Ladder and cat</summary>

![The yard gains ladder rails and rungs while the gaps remain open. The cat takes its reclining pose. In each run, the depth map stays fixed through 28 RGB estimates.](assets/hero.gif)

The ladder is an in-distribution example. The cat belongs to a held-out category. Each replay starts with Background Depth and Input Background (RGB), then shows Stage-1 Composite Depth alongside all 28 RGB estimates and the Output Composite Result (RGB).

</details>

[Open the animation](assets/hero.gif) · [Compare both scenes side by side](assets/process.jpg) · [English video captions](media/english.vtt)

### How close is Stage-1 Composite Depth to Ground-Truth Composite Depth?

| Input Background (RGB) | Output Composite Result (RGB) | Stage-1 Composite Depth | Ground-Truth Composite Depth |
| --- | --- | --- | --- |
| <img src="assets/comparison/fork-bg.jpg" width="200" alt="Input Background (RGB) shows a bare patterned tabletop"> | <img src="assets/comparison/fork-rgb.jpg" width="200" alt="Output Composite Result (RGB) shows a fork lying diagonally across the tabletop"> | <img src="assets/comparison/fork-pred.jpg" width="200" alt="Stage-1 Composite Depth shows the shape of the fork handle and tines"> | <img src="assets/comparison/fork-gt.jpg" width="200" alt="Ground-Truth Composite Depth from the paired photograph of the fork"> |
| <img src="assets/comparison/bear-bg.jpg" width="200" alt="Input Background (RGB) shows a bare rock"> | <img src="assets/comparison/bear-rgb.jpg" width="200" alt="Output Composite Result (RGB) shows a teddy bear sitting on the rock"> | <img src="assets/comparison/bear-pred.jpg" width="200" alt="Stage-1 Composite Depth shows the shape of the seated bear"> | <img src="assets/comparison/bear-gt.jpg" width="200" alt="Ground-Truth Composite Depth from the paired photograph of the seated bear"> |

The fork is added to a bare tabletop and the teddy bear to a bare rock. Compare the fork's tines and the bear's paws in the two depth maps. Each row uses one crop, and both maps use the same color scale. Ground-Truth Composite Depth is the relative depth estimated from the paired photograph with the object in place. Stage-1 full-frame AbsRel is 0.01356 for the fork and 0.04386 for the bear.

[Compare the refrigerator and scissors replacements](media/composite-depth-examples.jpg) · [Scissors boundary wipe](media/depth-wipe.gif)

## 📊 Results on unseen object categories

On 139 edits from 82 source scenes in the AnyInsertion++ category-disjoint split, D2R reduces depth error in the Output Composite Result (RGB) from **0.119 to 0.067** and raises PSNR from **21.6 to 24.0 dB** relative to the RGB-only baseline. The two AnyInsertion++ evaluation splits contain 426 paired edits in total.

| Geometry strategy | Output Composite Result (RGB) depth AbsRel ↓ | PSNR (dB) ↑ |
| --- | ---: | ---: |
| RGB-only baseline | 0.119 | 21.6 |
| Heuristic depth fusion | 0.098 | 20.3 |
| Joint depth and RGB denoising | 0.080 | 22.2 |
| **D2R** | **0.067** | **24.0** |

### What should Stage 1 predict?

![Stage-1 Composite Depth error for decoded-depth versus completed-scene feature supervision. Full-frame AbsRel is 0.10944 versus 0.07507, object interior 0.17114 versus 0.10770, and boundary band 0.24220 versus 0.18485. Lower is better.](assets/supervision.png)

With the same depth-prediction architecture, supervising the completed scene's encoder features reduces error over the full image, inside the inserted object, and along its boundary.

<details>
<summary>Read the exact Stage-1 values</summary>

| Stage-1 supervision | Full-frame AbsRel ↓ | Object interior ↓ | Boundary band ↓ |
| --- | ---: | ---: | ---: |
| Decoded depth | 0.10944 | 0.17114 | 0.24220 |
| **Completed-scene encoder features** | **0.07507** | **0.10770** | **0.18485** |

</details>

### How does the renderer learn to follow depth?

Supplying Stage-1 Composite Depth reduces the depth AbsRel of the Output Composite Result (RGB) from **0.119 to 0.108**. Training with depth denoising alone gives **0.081**, RGB-depth consistency alone gives **0.084**, and combining the two gives **0.067**. In a separate input swap with one fixed renderer, Stage-1 Composite Depth improves on heuristic fusion (0.06738 vs. 0.07155). Its full-frame advantage over a blank input (0.06771) has a paired interval that includes zero.

**A limitation.** In the picture-frame example at 1:04 in the presentation, feature supervision improves full-frame depth error while the decoded-depth predictor better matches the object's interior and boundary.

<a name="code-and-data"></a>
<a name="code-release"></a>

## 📦 Code release

The paper is under review. We plan to release the following in order.

☐ Release the **inference code** with official trained checkpoints and our curated AnyInsertion++ dataset.

☐ Release the **training code** for the Stage-1 composite depth predictor and the Stage-2 Depth-to-RGB renderer.

## 🙏 Acknowledgements

We thank the Insert-Anything authors for creating and sharing AnyInsertion. We built AnyInsertion++ on their dataset by filtering the training pairs and preparing 426 paired evaluation cases with composite-depth targets. [Insert-Anything project](https://song-wensong.github.io/insert-anything/) · [Original AnyInsertion dataset](https://huggingface.co/datasets/WensongSong/AnyInsertion) · [AnyInsertion++ curation details](https://arxiv.org/html/2610.09125v1#A3.SS1.SSS1)

We thank the Depth Anything team for sharing the ViT-L estimator that D2R adapts to predict composite depth. We thank Black Forest Labs for FLUX.1 Fill, which we use to render RGB under that depth, and FLUX.1 Redux, which supplies the reference-image embedding. [Depth Anything V2](https://depth-anything-v2.github.io/) · [FLUX.1 Fill](https://huggingface.co/black-forest-labs/FLUX.1-Fill-dev) · [FLUX.1 Redux](https://huggingface.co/black-forest-labs/FLUX.1-Redux-dev)

We are also grateful to the researchers behind Depth Anything V1 and V3, Depth Pro, Metric-Anything, InfiniDepth, Stable Diffusion 2, SDXL, and Qwen-Image for the models we used in our comparisons. [Funding acknowledgements in the paper](https://arxiv.org/html/2610.09125v1#Sx1)

## 📖 Citation

~~~bibtex
@article{jo2026d2r,
  title = {Depth-to-RGB: Repurposing a Frozen Depth Estimator for Geometry-Guided Compositing},
  author = {Jo, Sanghyun and Lim, Chae Yeon and Lee, Donghwan and Kim, Sihyun and Kim, Soo Ye and Kim, Kyungsu},
  journal = {arXiv preprint arXiv:2610.09125},
  year = {2026}
}
~~~
