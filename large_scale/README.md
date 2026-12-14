# Large-scale run: CINIC-10, ε ∈ {4, 8, 16}/255, adversarial training, 500 evaluation images

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/OmarAhmedElwekeil/adversarial-attacks-robustness-evaluation/blob/main/large_scale/adversarial_robustness_large.ipynb)

> [!WARNING]
> **Known problem: the adversarially trained (AT) models in this run are broken.** Results for the `baseline-AT` and
> `ensemble-AT` targets are **not valid**. Results for the `baseline` and `ensemble` targets are unaffected.
> [Details below](#known-problem-adversarial-training). A fixed run is planned.

This is the scaled-up version of [`../small_scale`](../small_scale).

| | Small-scale run | This run |
|---|---|---|
| Dataset | CIFAR-10 (50k train) | **CINIC-10**: 180k training images (train + valid), 90k held-out test images |
| Baseline | ResNet-9 | **ResNet-18** (25 epochs) |
| Ensemble | ResNet-9 + VGG + MobileNet | **ResNet-18 + WideResNet-16-4 + MobileNetV2** |
| ε | 8/255 | **4/255, 8/255, 16/255** |
| Defences | ensemble | ensemble + **Fast adversarial training** (both on their own and combined) |
| Evaluation images | 100 | **500**, plus 200 separate images for evolving GP programs |
| Reference attack | none | white-box **PGD-20** |

Every attack (GA, GP and PGD) is run at every ε against four targets: `baseline`, `ensemble` (soft vote), `baseline-AT` and `ensemble-AT`. Each adversarial set is also transferred to every other model.

## Clean accuracy (all 90,000 CINIC-10 test images)

| Model | Accuracy |
|---|---|
| ResNet-18 (baseline) | 88.72% |
| WideResNet-16-4 | 88.36% |
| MobileNetV2 | 86.94% |
| **Ensemble (soft)** | **89.82%** |
| Ensemble (hard) | 89.59% |
| ResNet-18-AT ⚠️ | 35.77% |
| WRN-16-4-AT | 52.16% |
| MobileNetV2-AT ⚠️ | 35.57% |
| Ensemble-AT (soft) ⚠️ | 46.53% |
| Ensemble-AT (hard) ⚠️ | 43.79% |

⚠️ These models are affected by the training bug described below.

## Attack success rate (direct attacks, 500 evaluation images)

ASR is the fraction of images the target classified correctly before the attack that it misclassifies afterwards.

| Attack | Target | ε = 4/255 | ε = 8/255 | ε = 16/255 |
|---|---|---|---|---|
| GA | baseline | 18.8% | 47.2% | 69.4% |
| GA | ensemble | 11.6% | 32.7% | 65.9% |
| GP | baseline | 34.6% | 78.4% | 88.0% |
| GP | ensemble | 22.6% | 65.7% | 88.4% |
| PGD (white-box) | baseline | 96.4% | 99.6% | 99.8% |
| PGD (white-box) | ensemble | 95.5% | 98.2% | 100.0% |
| GA | baseline-AT ⚠️ | 5.3% | 10.0% | 16.3% |
| GA | ensemble-AT ⚠️ | 1.9% | 4.2% | 10.3% |
| GP | baseline-AT ⚠️ | 6.3% | 8.9% | 17.9% |
| GP | ensemble-AT ⚠️ | 3.1% | 5.4% | 14.9% |
| PGD (white-box) | baseline-AT ⚠️ | 16.8% | 33.2% | 57.9% |
| PGD (white-box) | ensemble-AT ⚠️ | 16.1% | 39.8% | 69.3% |

The full table, with L∞, L2, query counts and run times, is in [`results/metrics_direct.csv`](results/metrics_direct.csv). It was recovered from the notebook's output. The full transfer table (`metrics_all.csv`) and the checkpoints are on the author's Google Drive and are not in this repo.

## Findings (baseline and ensemble targets only)

* **The attacks get much stronger as ε grows.** At 4/255, GA fools 19% of images and GP 35%. At 16/255, GA reaches 69% and GP 88%. All L∞ values stay within their ε.
* **GP beats GA here, at about a tenth of the query cost.**
  * At 8/255 on the baseline, GP fools 78% of images versus GA's 47%. GP uses about 300 queries per image (amortised) versus about 3,300 for GA.
  * The evolved program is essentially a pixel checkerboard, `checker(X, …)`. It generalises to unseen images: 66% success on held-out images against the ensemble, versus 68% on its training images.
* **GA makes much smaller perturbations.** At 8/255, GA's mean L2 is 0.40, compared with 1.72 for GP and 1.12 for PGD. GA finds image-specific, low-frequency changes, while GP applies one image-agnostic pattern at the full budget.
* **Ensembling helps against GA, much less against GP.**
  * Attacking the ensemble directly lowers GA success from 47% to 33% at 8/255, but GP still reaches 66%.
  * GA examples crafted on the baseline fool the ensemble only 6% of the time. GP's checkerboard exploits a weakness that all three architectures share.
  * At 16/255, both attacks fool the ensemble about as often as the baseline.
* **The white-box reference shows how much the black-box setting costs the attacker.** PGD fools 95% or more of images even at 4/255. With no gradients, GA and GP find far fewer adversarial examples.

## Known problem: adversarial training

The adversarially trained ResNet-18 and MobileNetV2 stopped after **2 of their 20 epochs**, and kept their epoch-1 weights. The cause is a bug in the training cell:

1. **The robustness monitor used a single class.** During adversarial training, robust accuracy was tracked on the first 1,000 test images. CINIC-10 is loaded in class order, so all 1,000 were **airplanes**, which made the estimate very noisy.
2. **This triggered a false early stop.** At epoch 2, while the one-cycle learning rate was still warming up, the airplane-only PGD accuracy fell by more than half. That fired the catastrophic-overfitting rule ("stop if robust accuracy < 50% of the best so far"). See `results/figures/adversarial_training.png`.

WideResNet-16-4-AT did train for all 20 epochs, but its monitored PGD accuracy of about 55% is inflated, because it was also measured on airplanes only.

**Effect:** the AT models are badly undertrained, at about 36% clean accuracy, so every result for `baseline-AT` and `ensemble-AT` is invalid. Their low attack success rates mostly reflect that ASR is computed only over the roughly 190 images that these weak models classify correctly. They do not show real robustness. The "AT costs 52.9% of clean accuracy" line in the notebook's discussion cell is a symptom of the bug, not a finding.

**Planned fix:**
* Track robust accuracy on 1,000 *shuffled* test images.
* Remove the early-stop rule, and keep the most robust checkpoint from the second half of training.
* Replace the inner FGSM step with **N-FGSM** (de Jorge et al., 2022). It costs the same as Fast-AT and is resistant to catastrophic overfitting.
* Retrain only the AT models, and rerun only the AT-target attacks. The standard models and the attacks on them are cached and stay as they are.

## Figures

![ASR vs ε](results/figures/asr_vs_eps.png)

![Examples at ε = 8/255](results/figures/examples_baseline_8_255.png)

More figures are in [`results/figures/`](results/figures): transfer matrices, norms and queries, GA convergence, GP evolution, adversarial-training curves, and examples at each ε.
