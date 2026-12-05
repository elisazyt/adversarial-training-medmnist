# Adversarial Training vs. Gaussian Augmentation for Robustness Against Corruptions in MedMNIST

*Note: This README was mostly AI generated. A detailed human writeup can be found in [`writeup.pdf`](writeup.pdf).*

[Mouton et al. (2026)](https://arxiv.org/abs/2604.22579) showed that adversarially trained models are more robust than standard models on [MedMNIST-C](https://arxiv.org/abs/2406.17536), a benchmark of realistic corruptions applied to medical images. However, they only reported the average over all corruptions. On CIFAR-10-C, [Ford et al. (2019)](https://arxiv.org/abs/1901.10513) found that adversarial training and Gaussian noise augmentation give similar robustness gains. This project asks **which corruptions adversarial training actually helps or hurts on medical images, and whether Gaussian augmentation is an equivalent, cheaper alternative**.

## Approach

- **Data:** PathMNIST (colon pathology, 9 tissue classes), using the official 89,996 / 10,004 / 7,180 split, with images resized to 32×32.
- **Models:** three WRN-16-8 networks trained from scratch for 30 epochs:
  - **Baseline:** trained on clean images.
  - **Gaussian:** trained with Gaussian noise augmentation, σ ~ U[0, 0.1].
  - **Adversarial:** TRADES, β = 5, with ℓ∞ PGD at ε = 4/255, 10 steps.
- **Evaluation:** balanced accuracy on:
  - the clean test set,
  - all 11 PathMNIST-C corruptions at 5 severities each, broken down per corruption, per category and per severity,
  - PGD attacks and Gaussian noise, as sanity checks.

All code is in [`adversarial_training_robustness.ipynb`](adversarial_training_robustness.ipynb), which was run on a Colab T4 GPU.

## Main findings

| Model | Clean | PGD (ε=4/255) | Noise (σ=0.1) | MedMNIST-C (avg) |
|---|---|---|---|---|
| Baseline | 86.1 | 3.4 | 14.1 | 53.8 |
| Gaussian | 86.4 | 20.8 | 81.9 | 61.7 |
| Adversarial | 81.0 | 59.5 | 32.5 | 68.6 |

- **Adversarial training gives the best average corruption robustness** (+15 points over the baseline), at a cost of about 5 points of clean accuracy.
- **The average hides a trade-off.** Adversarial training's gains come mostly from color corruptions (brightness, contrast, saturation: +20 to +44 points) and JPEG compression. It has little effect on blur, and it *hurts* on task-specific corruptions (stain deposits and bubbles).
- **Gaussian augmentation is not interchangeable with adversarial training here,** unlike on CIFAR-10-C. It gives smaller but consistent gains on every corruption and never hurts, but it barely helps on color.
