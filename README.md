<h2 align="center">SurgZSD: Zero-Shot Surgical Action Triplet Detection<br>
via Attribute Composition and Clinical Feasibility Inference</h2>

<p align="center">
  <a href="https://papers.miccai.org/miccai-2026/paper/3187_paper.pdf"><img src="https://img.shields.io/badge/Paper-MICCAI%202026-1f6feb" alt="Paper | MICCAI 2026" title="Read the paper (PDF)" height="20" align="middle"></a>&nbsp;&nbsp;&nbsp;<a href="https://github.com/DengNova">Zuxing Deng</a><sup>†</sup>, Ling Li<sup>†,✉︎</sup>, Xiaojian Li, Yuting Liu, Xiang Ma, Wenrui Zhou
</p>

[SurgZSD](https://papers.miccai.org/miccai-2026/1019-Paper3187.html) predicts a bounding box and an ⟨instrument, verb, target⟩ triplet for each instrument in a surgical frame. To add a new instrument class, we specify the attributes of its tip, joint and shaft.

![A closed-set model predicts a grasper and gallbladder in a prostatectomy frame. SurgZSD uses visual attributes to identify the forceps and prostate.](figs/surgzsd-motivation.png)

*Figure 1. Motivation.* The yellow insulating block and curved jaws help SurgZSD recognize forceps even when this instrument class is absent from the training set.

### Method

We fine-tune Grounding DINO on CholecTrack20 to locate instruments. For each detection, Qwen3VL-plus describes the instrument, its interaction with tissue and the target. Medical Knowledge-Guided Attribute Composition (MKAC) matches these descriptions to predefined attribute profiles and ranks the labels for each component.

Clinical Feasibility-Constrained Joint Inference (CFCJI) evaluates every combination of the top *K* labels per component. Each triplet receives three visual scores and two compatibility scores for the instrument–verb and instrument–target pairs. We select the triplet with the highest total score.

![SurgZSD framework. Stage A detects instruments, Stage B matches attributes to candidate labels, and Stage C selects the highest-scoring triplet.](figs/surgzsd-framework.png)

### Datasets

**Laparoscopic cholecystectomy.** We fine-tune the detector using instrument bounding boxes from [CholecTrack20](https://github.com/CAMMA-public/cholectrack20). For closed-set testing, we use 1,128 frames from the [CholecT50](https://github.com/CAMMA-public/cholect50) challenge validation split. The [annotation file](data/surgzsd_cholect_test.json) pairs 1,319 instrument bounding boxes with their corresponding action triplets.

[Download test annotations (JSON)](https://raw.githubusercontent.com/DengNova/SurgZSD/main/data/surgzsd_cholect_test.json) · [Original images from CholecT50](https://github.com/CAMMA-public/cholect50/blob/master/docs/README-Downloads.md#cholect50-challenge-validation-set) · [Nwoye et al.](https://github.com/CAMMA-public/cholect50/blob/master/docs/README-Downloads.md#cite-ct2022) · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

**Robot-assisted prostatectomy.** We manually annotated 1,377 frames from [ProstaTD](https://github.com/chen-yiliang/ProstaTD) to create the SurgZSD zero-shot test set. The [annotation file](data/surgzsd_prostatd_test.json) contains 2,314 instrument bounding boxes. Of these, 2,297 have complete triplets and 17 have `null` values for `action` and `target`.

[Download test annotations (JSON)](https://raw.githubusercontent.com/DengNova/SurgZSD/main/data/surgzsd_prostatd_test.json) · [Request the original images from ProstaTD](https://github.com/chen-yiliang/ProstaTD#download-access)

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
