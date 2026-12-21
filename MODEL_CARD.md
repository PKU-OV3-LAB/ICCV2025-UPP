---
language: [en]
library_name: pytorch
tags:
- arxiv:2507.18997
- point-cloud
- point-cloud-classification
- part-segmentation
- parameter-efficient-fine-tuning
- point-cloud-denoising
- point-cloud-completion
---

# UPP: Unified Point-Level Prompting for Robust Point Cloud Analysis

Zixiang Ai, Zhenyu Cui, Yuxin Peng, Jiahuan Zhou. ICCV 2025, pp. 27359–27368.

[CVF paper](https://openaccess.thecvf.com/content/ICCV2025/html/Ai_UPP_Unified_Point-Level_Prompting_for_Robust_Point_Cloud_Analysis_ICCV_2025_paper.html) · [arXiv](https://arxiv.org/abs/2507.18997) · [Project page](https://azx030512.github.io/papers/upp/) · [Code](https://github.com/PKU-OV3-LAB/ICCV2025-UPP)

## Model and intended use

UPP adapts a pretrained point cloud analysis model to noisy and incomplete inputs. The Rectification Prompter predicts point displacements, the Completion Prompter adds points in missing regions, and the Shape-Aware Unit incorporates the updated geometry into a frozen backbone. The reported tasks are object classification and part segmentation. The paper studies ModelNet40, ShapeNet55, ScanObjectNN OBJ_ONLY and ShapeNetPart under the corruption protocols described in the paper and supplement.

## Evaluation

Table 1 reports overall accuracy without test-time voting, with 25% point removal, 24 outliers and 64 surface-noise points. Fewer trainable parameters do not imply fewer inference FLOPs. On corrupted ShapeNetPart, full fine-tuning retains higher class and instance mIoU (supplementary Table 5).

| Backbone | Method | Trainable (M) | GFLOPs | Noisy ModelNet40 (OA %) | Noisy ShapeNet55 (OA %) |
|---|---|---:|---:|---:|---:|
| Point-MAE | full fine-tuning | 22.1 | 4.8 | 89.42 | 88.13 |
| Point-MAE | UPP | 1.4 | 6.5 | 92.95 | 90.40 |
| ReCon | full fine-tuning | 43.6 | 5.3 | 89.67 | 89.01 |
| ReCon | UPP | 1.4 | 6.5 | 91.69 | 89.68 |
| Point-FEMAE | full fine-tuning | 27.4 | 5.0 | 89.59 | 88.63 |
| Point-FEMAE | UPP | 1.4 | 6.5 | 91.94 | 90.08 |

[Original Table 1](https://azx030512.github.io/papers/upp/evidence.html#t1) · [Segmentation results](https://azx030512.github.io/papers/upp/evidence.html#t5) · [Machine-readable results](https://azx030512.github.io/papers/upp/data/results.json)

## Weights and reproduction

The repository links upstream Point-MAE, ReCon and Point-FEMAE backbone weights. Its downstream commands also require prompter checkpoints. Those files are not in the published checkout. This card hosts documentation only, not trained UPP weights. See the [weight inventory](https://github.com/PKU-OV3-LAB/ICCV2025-UPP#checkpoint-release), [quick start](https://github.com/PKU-OV3-LAB/ICCV2025-UPP#quick-start) and [machine-readable paper metadata](https://github.com/PKU-OV3-LAB/ICCV2025-UPP/blob/main/research.json).

## Citation

```bibtex
@InProceedings{Ai_2025_ICCV,
    author    = {Ai, Zixiang and Cui, Zhenyu and Peng, Yuxin and Zhou, Jiahuan},
    title     = {UPP: Unified Point-Level Prompting for Robust Point Cloud Analysis},
    booktitle = {Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV)},
    month     = {October},
    year      = {2025},
    pages     = {27359-27368}
}
```
