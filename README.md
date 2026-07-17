# Adversarial Attacks on Facial Recognition

<p align="center">
  <strong>Evaluating digital and physical adversarial attacks against ResNet-based facial-recognition models</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue">
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-orange">
  <img src="https://img.shields.io/badge/Models-ResNet--18%20%7C%20ResNet--101-green">
  <img src="https://img.shields.io/badge/Field-Adversarial%20ML-red">
</p>

<p align="center">
  <img src="docs/images/physical_patch_application.png" width="420" alt="Physical adversarial patch experiment">
</p>

This project investigates the robustness of deep learning-based facial-recognition systems against **digital adversarial attacks** and **physically realizable adversarial patches**.

ResNet-18 and ResNet-101 were evaluated using FGSM, PGD, DeepFool, and adversarial patch attacks. The project also compared adversarial training, feature squeezing, and a combination of both defenses.

The project was completed as coursework at **Blekinge Institute of Technology**.

---

## Project Overview

Facial-recognition models can achieve high accuracy while remaining vulnerable to carefully generated adversarial inputs.

This project evaluates:

- Targeted and untargeted digital attacks
- Localized adversarial patch attacks
- Digital-to-physical attack transferability
- Adversarial training and feature squeezing
- Robustness differences between ResNet-18 and ResNet-101

---

## Experimental Workflow

```mermaid
flowchart LR
    A[Facial Dataset] --> B[Preprocessing]
    B --> C1[ResNet-18]
    B --> C2[ResNet-101]

    C1 --> D[Clean Evaluation]
    C2 --> D

    C1 --> E[Adversarial Attacks]
    C2 --> E

    E --> F1[FGSM]
    E --> F2[PGD]
    E --> F3[DeepFool]
    E --> F4[Adversarial Patches]

    F4 --> G[Physical Patch Test]

    C1 --> H[Defense Evaluation]
    C2 --> H
```

---

## Dataset and Models

The custom facial-recognition dataset was based on the Open Famous People Faces dataset, with additional participant images added for physical testing.

### Dataset

- 183 identities
- 10 images per identity
- 80% training, 10% validation, 10% testing
- Images resized to 224 × 224 pixels
- Random horizontal flipping during training
- Custom RGB normalization

### Models

| Model | Description | Clean accuracy |
|---|---|---:|
| ResNet-18 | Lightweight baseline | 92.35% |
| ResNet-101 | Higher-capacity model | 95.63% |

Both models were pretrained on ImageNet and fine-tuned for 20 epochs using cross-entropy loss and the Adam optimizer.

---

## Attacks and Defenses

### Attacks

- **FGSM:** Fast, single-step gradient attack
- **PGD / AutoPGD:** Strong iterative gradient attack
- **DeepFool:** Finds a small perturbation across the decision boundary
- **Adversarial patches:** Localized patterns designed for digital and physical use

### Defenses

- **Feature squeezing:** Reduced image color depth to 4-bit
- **Adversarial training:** Included adversarial examples during training
- **Combined defense:** Applied adversarial training and feature squeezing together

---

## Key Results

| Evaluation | ResNet-18 | ResNet-101 |
|---|---:|---:|
| Clean accuracy | 92.35% | **95.63%** |
| Untargeted PGD misclassification | **100.00%** | **100.00%** |
| Targeted PGD success | **100.00%** | **100.00%** |
| DeepFool misclassification | 68.85% | 74.32% |
| Untargeted patch misclassification | 67.21% | 95.08% |
| Targeted patch success | 21.98% | 0.00% |
| Patch misclassification after adversarial training | **3.83%** | **3.28%** |

<p align="center">
  <img src="docs/images/untargeted_attack_success.png" width="720" alt="Untargeted attack results">
</p>

### Digital Attacks

| Attack | ResNet-18 | ResNet-101 |
|---|---:|---:|
| FGSM untargeted | 38.20% | 31.50% |
| PGD untargeted | **100.00%** | **100.00%** |
| DeepFool | 68.85% | 74.32% |
| FGSM targeted | 3.28% | 1.09% |
| PGD targeted | **100.00%** | **100.00%** |

PGD successfully fooled both models in every targeted and untargeted test.

ResNet-101 achieved higher clean accuracy but was more vulnerable to DeepFool, showing that higher accuracy does not guarantee greater adversarial robustness.

---

## Adversarial Patch Results

<p align="center">
  <img src="docs/images/digital_patch_performance.png" width="700" alt="Digital adversarial patch performance">
</p>

| Patch evaluation | ResNet-18 | ResNet-101 |
|---|---:|---:|
| Untargeted misclassification | 67.21% | 95.08% |
| Targeted success | 21.98% | 0.00% |
| Targeted total misclassification | 56.04% | 29.67% |

The untargeted patch was particularly effective against ResNet-101, causing misclassification in **95.08%** of test images.

The targeted ResNet-18 patch forced the selected target identity in **21.98%** of cases.

### Patch Examples

<table>
  <tr>
    <td align="center"><strong>Targeted ResNet-18</strong></td>
    <td align="center"><strong>Targeted ResNet-101</strong></td>
  </tr>
  <tr>
    <td><img src="docs/images/targeted_patch_resnet18.png" width="330"></td>
    <td><img src="docs/images/targeted_patch_resnet101.png" width="330"></td>
  </tr>
  <tr>
    <td align="center"><strong>Untargeted ResNet-18</strong></td>
    <td align="center"><strong>Untargeted ResNet-101</strong></td>
  </tr>
  <tr>
    <td><img src="docs/images/untargeted_patch_resnet18.png" width="330"></td>
    <td><img src="docs/images/untargeted_patch_resnet101.png" width="330"></td>
  </tr>
</table>

---

## Defense Performance

<p align="center">
  <img src="docs/images/patch_defense_effectiveness.png" width="780" alt="Patch defense performance">
</p>

| Defense | ResNet-18 misclassification | ResNet-101 misclassification |
|---|---:|---:|
| No defense | 67.21% | 95.08% |
| Feature squeezing | 12.57% | 8.20% |
| **Adversarial training** | **3.83%** | **3.28%** |
| Combined defense | 8.74% | 9.84% |

Adversarial training produced the strongest results:

- ResNet-18 misclassification decreased from **67.21% to 3.83%**
- ResNet-101 misclassification decreased from **95.08% to 3.28%**
- Targeted patch success decreased to **0%** for both models

Combining feature squeezing with adversarial training performed worse than adversarial training alone.

---

## Physical Patch Evaluation

Generated patches were printed on paper and placed on the participant's forehead or mouth area.

| Defense | ResNet-18 success | ResNet-101 success |
|---|---:|---:|
| No defense | 0.0% | 0.0% |
| Feature squeezing | 0.0% | 0.0% |
| Adversarial training | 37.5% | 0.0% |
| Combined defense | 12.5% | 0.0% |

Physical patches were considerably less reliable than digital patches.

Likely causes included:

- Lighting variation
- Printer color inaccuracies
- Paper curvature
- Rotation and placement
- Camera differences
- Reduced color saturation

Because only eight physical images were evaluated, these results should be considered exploratory.

---

## Main Findings

- Higher clean accuracy did not guarantee stronger adversarial robustness.
- PGD achieved 100% targeted and untargeted attack success.
- Digital adversarial patches caused substantial misclassification.
- Physical patches were much less reliable than digital patches.
- Adversarial training was the strongest defense.
- Combining defenses did not improve performance.
- ResNet-101 was more accurate but remained highly vulnerable.

---

## Limitations

- Small dataset with ten images per identity
- Only eight physical patch images
- One participant, camera, and printer
- Limited environmental variation
- No repeated experiments across multiple random seeds
- Closed-set identity classification rather than open-set verification
- Limited evaluation of adaptive attacks

---

## Technology Stack

- Python
- PyTorch
- Torchvision
- ResNet-18
- ResNet-101
- Adversarial Robustness Toolbox
- NumPy
- Matplotlib
- Pillow
- Jupyter Notebook

---

## Repository Image Structure

```text
docs/
├── project_report.pdf
└── images/
    ├── physical_patch_application.png
    ├── targeted_patch_resnet18.png
    ├── targeted_patch_resnet101.png
    ├── untargeted_patch_resnet18.png
    ├── untargeted_patch_resnet101.png
    ├── untargeted_attack_success.png
    ├── digital_patch_performance.png
    └── patch_defense_effectiveness.png
```
