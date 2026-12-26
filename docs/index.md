# Computer Vision and Perceptive AI

**Group Research Project | Vietnamese-German University (VGU) | 2026–2027**

**Proposed topic:** A Comparative Study of CNN and Vision Transformer Robustness for Traffic Sign Recognition under Adverse Imaging Conditions

[Code Repository](https://github.com/TruongQuangCam/cv-research-project-2026)

## Project Milestones

| Milestone | Description | Status |
|---|---|---|
| G1 | Research Proposal | Draft – team confirmation pending |
| G2 | Literature Review | Pending |
| G3 | Experimental Design | Pending |
| G4 | Preliminary Results | Pending |
| G5 | Final Submission | Pending |
| G6 | Presentation and Defence | Pending |

## G1 – Research Proposal

### 1. Team

- Truong Quang Cam – project proposer and proposed team leader.
- Additional members: pending confirmation.

Team composition and the proposed topic are subject to lecturer approval.

### 2. Research Problem and Significance

Traffic sign recognition is an important perception task for autonomous vehicles and driver assistance systems. Low illumination, blur and image noise can reduce classification performance even when a model performs well on clean images.

This study proposes to compare ResNet-18, a convolutional neural network (CNN), and Swin-Tiny, a hierarchical Vision Transformer, under controlled image degradations. Choi et al. (2026) provide a robustness evaluation of CNN-based classifiers, including ResNet-18. Extending that comparison to Swin-Tiny motivates this project. The wider research gap will be investigated in G2.

The study focuses on classification of cropped traffic sign images, not traffic sign detection or the safety of a complete autonomous driving system.

### 3. Research Question and Hypothesis

**Research question:** Which model, ResNet-18 or Swin-Tiny, better preserves traffic sign classification performance under low-light, blur and Gaussian-noise conditions?

**Hypothesis:** Swin-Tiny will show a smaller average reduction in macro-F1 than ResNet-18 across the selected corruption types and severity levels. This is a hypothesis to be tested, not an established result.

### 4. Initial Relevant Research Papers

1. He, K., Zhang, X., Ren, S., & Sun, J. (2016). *Deep Residual Learning for Image Recognition*. CVPR, 770–778. [Paper](https://openaccess.thecvf.com/content_cvpr_2016/html/He_Deep_Residual_Learning_CVPR_2016_paper.html). Introduces residual learning, the foundation of ResNet-18.
2. Liu, Z., Lin, Y., Cao, Y., Hu, H., Wei, Y., Zhang, Z., Lin, S., & Guo, B. (2021). *Swin Transformer: Hierarchical Vision Transformer Using Shifted Windows*. ICCV. [Paper](https://openaccess.thecvf.com/content/ICCV2021/papers/Liu_Swin_Transformer_Hierarchical_Vision_Transformer_Using_Shifted_Windows_ICCV_2021_paper.pdf). Introduces the architecture used by Swin-Tiny.
3. Choi, W., Caka, K., Shah, A., Khan, T. A., Ahmed, I., & Ali, R. H. (2026). *Comparative Evaluation of Deep Traffic Sign Classification Models Under Visual Degradations and Interpretability Analysis*. Algorithms, 19(7), 557. [Paper](https://doi.org/10.3390/a19070557). Provides a reference protocol and candidate result for partial reproduction.

The literature review will be expanded in G2.

### 5. Dataset, Benchmark and Preliminary Experimental Plan

- **Dataset:** [German Traffic Sign Recognition Benchmark (GTSRB)](https://benchmark.ini.rub.de/gtsrb_dataset.html), containing 43 traffic sign categories.
- **Benchmark:** Evaluate both models on clean images and matched images with controlled low-light, Gaussian blur and Gaussian noise at three severity levels.
- **Metrics:** Macro-F1 (primary), accuracy, reduction in macro-F1 from the clean baseline, and inference time measured on the same hardware.
- **Partial reproduction:** Reproduce a selected ResNet-18 result from Choi et al. using the published protocol where feasible. Document any deviations.
- **New comparison:** Fine-tune pretrained ResNet-18 and Swin-Tiny using the same data partitions, corruption realizations and comparable tuning budgets. Keep test data separate from model selection and analyze representative classification failures.
- **Feasibility:** Both models passed preliminary synthetic forward/backward tests on a MacBook M1. Full training and evaluation have not yet been performed.
- **Reproducibility:** Record code, dependencies, random seeds, data preparation, experimental settings and results in the shared repository.

The detailed design and computing requirements will be finalized in G3.

### 6. Preliminary Division of Tasks

| Work package | Proposed responsibility |
|---|---|
| Literature review and research design | Project proposer |
| Dataset preparation and corruption generation | Pending team confirmation |
| Baseline reproduction and ResNet-18 experiments | Pending team confirmation |
| Swin-Tiny experiments and comparative analysis | Pending team confirmation |

Roles are provisional. The scope and allocation of tasks will be finalized after team confirmation and lecturer approval.

### AI Disclosure Statement

ChatGPT was used to assist in identifying literature, developing the proposed research question and methodology, drafting and revising the proposal, and preparing preliminary model execution tests. The project proposer ran the preliminary tests locally. No full training or experimental evaluation results are claimed. The project proposer is responsible for verifying the references, methodology and submitted content.

