<h2 align="center">SurgZSD: Zero-Shot Surgical Action Triplet Detection<br>
via Attribute Composition and Clinical Feasibility Inference</h2>

<p align="center">
  <a href="https://papers.miccai.org/miccai-2026/paper/3187_paper.pdf"><img src="https://img.shields.io/badge/Paper-MICCAI%202026-1f6feb" alt="Paper | MICCAI 2026" title="Read the paper (PDF)" height="20" align="middle"></a>&nbsp;&nbsp;&nbsp;<a href="https://github.com/DengNova">Zuxing Deng</a><sup>†</sup>, Ling Li<sup>†,✉︎</sup>, Xiaojian Li, Yuting Liu, Xiang Ma, Wenrui Zhou
</p>

[SurgZSD](https://papers.miccai.org/miccai-2026/1019-Paper3187.html) predicts a bounding box and an ⟨instrument, verb, target⟩ triplet for each instrument in a surgical frame. To add a new instrument class, we specify the attributes of its tip, joint and shaft.

![Zero-shot predictions on ProstaTD. Each row compares the ground truth, SurgVLP, Qwen3VL-plus and SurgZSD on the same frame.](figs/surgzsd-examples.png)

*Zero-shot detection on ProstaTD.* In all three examples, SurgZSD correctly identifies the forceps action as *retract*. Qwen3VL-plus predicts *grasp* in each case.

### Method

We fine-tune Grounding DINO on CholecTrack20 to locate instruments. For each detection, Qwen3VL-plus describes the instrument, its interaction with tissue and the target. Medical Knowledge-Guided Attribute Composition (MKAC) matches these descriptions to predefined attribute profiles and ranks the labels for each component.

Clinical Feasibility-Constrained Joint Inference (CFCJI) evaluates every combination of the top *K* labels per component. Each triplet receives three visual scores and two compatibility scores for the instrument–verb and instrument–target pairs. We select the triplet with the highest total score.

![SurgZSD framework. Stage A detects instruments, Stage B matches attributes to candidate labels, and Stage C selects the highest-scoring triplet.](figs/surgzsd-framework.png)

### Datasets

[CholecTrack20](https://github.com/CAMMA-public/cholectrack20) and [CholecT50](https://github.com/CAMMA-public/cholect50) both cover laparoscopic cholecystectomy. We use the instrument bounding boxes in CholecTrack20 to fine-tune the detector and the action triplet annotations in CholecT50 for closed-set evaluation. Our zero-shot evaluation on [ProstaTD](https://github.com/chen-yiliang/ProstaTD) tests whether SurgZSD transfers to robot-assisted prostatectomy.

### Results

We manually annotated 1,377 ProstaTD frames for zero-shot evaluation. They contain instrument, verb and target classes absent from CholecT50. For closed-set evaluation, we used the 1,128 frames in the official CholecT50 challenge test set.

| Setting | Dataset | Instrument mAP | Instrument mAR | Triplet accuracy | Triplet mAP<sub>IVT</sub> |
|:---|:---|---:|---:|---:|---:|
| Zero-shot | ProstaTD | 36.24% | 73.90% | 11.33% | 6.42% |
| Closed-set | CholecT50 | 65.39% | — | — | 4.68% |

Triplet accuracy counts exact matches across all three labels. Triplet mAP also requires a box IoU above 0.5. A dash indicates an unreported metric.

<details>
<summary>Zero-shot comparison and ablation study</summary>

On ProstaTD, SurgZSD improves triplet accuracy by 5.65 percentage points over Qwen3VL-plus. Joint inference raises accuracy from 8.93% to 11.33%.

| Method | Triplet accuracy | Triplet mAP<sub>IVT</sub> |
|:---|---:|---:|
| SurgVLP | 0.04% | 4.28% |
| Qwen3VL-plus | 5.68% | 5.69% |
| SurgZSD without MKAC and CFCJI | 6.84% | 5.72% |
| SurgZSD without CFCJI | 8.93% | 6.24% |
| **SurgZSD** | **11.33%** | **6.42%** |

See Tables 1 and 3 in the [MICCAI 2026 paper](https://papers.miccai.org/miccai-2026/1019-Paper3187.html).

</details>

### Citation

```bibtex
@InProceedings{DenZux_SurgZSD_MICCAI2026,
        author = { Deng, Zuxing AND Li, Ling AND Li, Xiaojian AND Liu, Yuting AND Ma, Xiang AND Zhou, Wenrui},
        title = { { SurgZSD: Zero-Shot Surgical Action Triplet Detection via Attribute Composition and Clinical Feasibility Inference } },
        booktitle = {Medical Image Computing and Computer Assisted Intervention -- MICCAI 2026},
        year = {2026},
        publisher = {Springer Nature Switzerland},
        volume = {LNCS 16892},
        month = {September},
        page = {583 -- 593}
}
```

### Acknowledgments

Our detector builds on [Open-GroundingDino](https://github.com/longzw1997/Open-GroundingDino) by Zuwei Long and Wei Li, and [Grounding DINO](https://github.com/IDEA-Research/GroundingDINO). We thank the authors of [DINO](https://github.com/IDEA-Research/DINO) and [GLIP](https://github.com/microsoft/GLIP) for their contributions to the underlying codebase. See the [Open-GroundingDino license](https://github.com/longzw1997/Open-GroundingDino/blob/main/LICENSE) for the upstream copyright notice.

### License

The [MIT License](LICENSE) applies to the original SurgZSD project materials in this repository. The paper, its figures and third-party materials remain subject to their respective terms.
