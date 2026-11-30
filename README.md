# Adversarial Vulnerabilities in Facial Recognition Systems

Blekinge Institute of Technology coursework on the robustness of closed-set facial identity classification. The study compared ResNet-18 and ResNet-101 under clean, perturbed and defended conditions. See the [original report](Report.pdf) for methodology and academic attribution.

## Study design

The coursework used transfer learning with PyTorch and Torchvision and evaluated robustness with the Adversarial Robustness Toolbox. It reported an 80/10/10 train, validation and test split on a dataset of 183 known identities. Adversarial training and feature squeezing were compared with an undefended baseline.

| Historical result | ResNet-18 | ResNet-101 |
| --- | ---: | ---: |
| Clean accuracy | 92.35% | 95.63% |
| Digital patch misclassification, undefended | 67.21% | 95.08% |
| Digital patch misclassification, feature squeezing | 12.57% | 8.20% |
| Digital patch misclassification, adversarial training | 3.83% | 3.28% |

The higher clean accuracy of ResNet-101 did not translate to greater robustness in the digital patch evaluation. Adversarial training had the lowest misclassification rate among the tested defenses for that condition. These figures are historical coursework results from one experimental setup. The eight-image physical evaluation, limited random-seed evidence and closed-set design constrain what can be inferred about real-world verification systems.

## Reproducibility and data provenance

The [archived notebook](project.ipynb) contains the original experiment. It depends on Python, PyTorch, Torchvision, NumPy, Matplotlib, and the Adversarial Robustness Toolbox. The environment and split were not recorded in a lockfile or an independent split manifest. The notebook and historical figures have not been independently rerun.

The dataset was based on Open Famous People Faces and included participant images for the coursework. The repository tree contains Git LFS references for photos and model checkpoints. Redistribution rights and participant consent need to be verified before redistributing any of those artifacts. Deserialize PyTorch checkpoints only from a trusted source, using weights-only loading when compatible.

The existing [MIT license](LICENSE.txt) applies to project code. Dataset, participant images and model artifacts need their own provenance and permissions.
