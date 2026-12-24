<div align="center">

# VLM as an Editing Pilot: VLM-Steered Velocity Control for Flow-Based Image Editing

**WACV 2027**

[Kuan-Shen Chiu](https://kuanshen77.github.io/)<sup>1,4\*</sup>, [Jia-Wei Liao](https://jwliao1209.github.io/)<sup>1\*</sup>, Yu-Chieh Chao<sup>3</sup>, [Li-Xuan Peng](https://alexpeng517.github.io/)<sup>2</sup>,<br>
[Wei-Yun Ma](https://homepage.iis.sinica.edu.tw/pages/ma/)<sup>4†</sup>, [Cheng-Fu Chou](https://www.csie.ntu.edu.tw/~ccf/)<sup>1</sup>

<sup>1</sup>National Taiwan University &nbsp; <sup>2</sup>National Tsing Hua University<br>
<sup>3</sup>University of California, Davis &nbsp; <sup>4</sup>Institute of Information Science, Academia Sinica

<sub>\* Equal contribution &nbsp; † Corresponding author</sub>

[![Project Page](https://img.shields.io/badge/Project-Page-ff6a3d)](https://kuanshen77.github.io/V2C-Edit/)
[![arXiv](https://img.shields.io/badge/arXiv-2611.10066-b31b1b)](https://arxiv.org/abs/2611.10066)
[![Video](https://img.shields.io/badge/YouTube-Video-red)](https://youtu.be/uPvdQ8ofsLU)
[![Poster](https://img.shields.io/badge/Poster-PDF-c1202f)](docs/static/poster.pdf)

</div>

<p align="center">
  <img src="docs/static/images/teaser.webp" alt="For the instruction “Add a dog”, FlowEdit leaves the bed empty, a fixed switch changes the whole room, and V2C-Edit adds the dog while keeping the room" width="100%">
</p>

## Overview

**V2C-Edit** is a training-free framework for text-guided image editing with flow models. FlowEdit ties the edit closely to the source image, which can cause *zero-edit*: the output barely changes and the requested edit never appears. V2C-Edit replaces this fixed coupling with per-step control, letting a vision-language model (VLM) choose the editing velocity at every timestep.

- **Coupling-controlled velocities.** Builds up to four candidates per step (coupled, one-step decoupled, extrapolated, and persistent decoupled), ranging from conservative to strong edits.
- **Instruction-Level Similarity (ILS).** Uses VLM hidden states to measure whether the change from the source to each candidate's preview follows the instruction, then selects the highest-scoring velocity.
- **Two-stage adaptive masking.** Once ILS is high enough, concentrates the update on regions predicted to change, and keeps the mask only if ILS does not drop.

<p align="center">
  <img src="docs/static/images/pipeline.webp" alt="V2C-Edit pipeline" width="100%">
</p>

## Highlights

Instruction alignment (IA, 0–10, scored by GPT-4.1) and PSNR on unedited regions:

| Backbone | Benchmark | IA: FlowEdit | IA: V2C-Edit | PSNR: FlowEdit | PSNR: V2C-Edit |
| :-- | :-- | :-: | :-: | :-: | :-: |
| FLUX-dev | MagicBrush | 5.56 | **6.07** | **17.48** | 17.44 |
| FLUX-dev | PIE-Bench | 5.32 | **5.85** | 21.82 | **21.84** |
| Stable Diffusion 3 | MagicBrush | 6.28 | **6.45** | **17.65** | 17.64 |
| Stable Diffusion 3 | PIE-Bench | 6.63 | **6.77** | 22.17 | **22.49** |

- In a user study with 70 participants, V2C-Edit received **53.8%** of the choices among four methods (FlowAlign 18.5%, FlowEdit 16.7%, DNAEdit 11.0%).
- ILS scores the unedited source at least as high as the ground-truth edit in only **2.43%** of cases, compared with 35.88% for target-caption CLIP similarity.
- V2C-Edit takes about **one third of the time** of a brute-force search over FlowEdit's switch point (26.44 s vs. 79.99 s per image on an NVIDIA H100).

See the [project page](https://kuanshen77.github.io/V2C-Edit/) for full results and qualitative examples.

## Code

🚧 The code is being prepared and will be released in this repository. Stay tuned!

## Citation

If you find this work useful, please consider citing:

```bibtex
@inproceedings{chiu2027v2cedit,
  title     = {VLM as an Editing Pilot: VLM-Steered Velocity Control for Flow-Based Image Editing},
  author    = {Chiu, Kuan-Shen and Liao, Jia-Wei and Chao, Yu-Chieh and Peng, Li-Xuan
               and Ma, Wei-Yun and Chou, Cheng-Fu},
  booktitle = {Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)},
  year      = {2027}
}
```

## License

This project is released under the [MIT License](LICENSE).
