# Small-scale run: CIFAR-10, ε = 8/255, 100 evaluation images

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/OmarAhmedElwekeil/adversarial-attacks-robustness-evaluation/blob/main/small_scale/adversarial_robustness.ipynb)

Machine Learning course individual project (Project A: Adversarial Machine Learning).

This notebook generates black-box adversarial examples on **CIFAR-10** with two evolutionary methods, a **Genetic Algorithm** and **Genetic Programming**. It then tests whether an **ensemble** of diverse CNNs is more robust than a single baseline classifier.

Both attacks only see the model's output scores, never its gradients. Each image sent to a model counts as one query. All perturbations are limited to **L∞ ≤ ε = 8/255**.

## Pipeline

| Part | What it does |
|---|---|
| 1. Baseline | CIFAR-10. A ResNet-9 trained to **90.75%** held-out test accuracy, then frozen. Uses 100 fixed, correctly classified evaluation images and a separate set of 50 images for evolving GP programs. |
| 2. GA attack | A per-image 3×8×8 chromosome, upsampled bilinearly to an ε-bounded perturbation. Uses a margin + L2 fitness, tournament selection with elitism, uniform crossover, and adaptive Gaussian plus attenuation mutation. |
| 3. GP attack | Strongly typed GP (DEAP) that evolves image-transformation programs. It has 10 image operations (brightness, contrast, blur, sharpen, noise, checker, shift, rotate, colour, blend) and fitness = ASR − size penalty − L2 penalty. It is tested on unseen images. |
| 4. Ensemble | ResNet-9 + VGG-style + MobileNet-style models, combined by soft and hard voting. |
| 5. Evaluation | Clean and adversarial accuracy, ASR, L∞ and L2, and query cost, for both transfer and adaptive (direct) attacks. |

## Results

Clean held-out test accuracy on all 10,000 test images:

| ResNet-9 (baseline) | VGG-style | MobileNet-style | Ensemble (soft) | Ensemble (hard) |
|---|---|---|---|---|
| 90.75% | 90.02% | 88.17% | **91.65%** | 91.46% |

Attacks on the 100 fixed evaluation images (ε = 8/255):

| Attack | Crafted against | Evaluated on | Setting | Adv. acc | ASR | Mean L∞ | Mean L2 | Queries / img |
|---|---|---|---|---|---|---|---|---|
| GA | baseline | baseline | direct | 74.0% | 26.0% | 0.0294 | 0.685 | 4,194 |
| GP | baseline | baseline | direct | 67.0% | **33.0%** | 0.0314 | 1.606 | 422* |
| GA | baseline | ensemble (soft) | transfer | 96.0% | 2.0% | 0.0294 | 0.685 | – |
| GP | baseline | ensemble (soft) | transfer | 71.0% | 28.6% | 0.0314 | 1.606 | – |
| GA | ensemble (soft) | ensemble (soft) | adaptive | 86.0% | 12.2% | 0.0298 | 0.676 | 4,700 |
| GP | ensemble (soft) | ensemble (soft) | adaptive | 74.0% | 25.5% | 0.0305 | 1.668 | 370* |

\* GP cost is the total queries used to evolve the program, plus one query per test image, divided over the 100 test images. Once a program has been evolved, attacking a new image costs **1 query**.

The full table, including hard-voting results, is in [`results/metrics.csv`](results/metrics.csv). Per-member accuracy is in [`results/member_accuracy.csv`](results/member_accuracy.csv).

### Best evolved GP programs

```
vs baseline:  checker(blur(X), -0.976)   # blur, then add a pixel checkerboard (±0.049, clipped to ε)
vs ensemble:  checker(X, -0.609)         # add a pixel checkerboard (±0.030)
```

The size penalty pushed evolution toward very short programs. The one operation that survived is a **high-frequency checkerboard**, a pattern CNNs are known to be sensitive to. It works as an image-agnostic attack that fools about a third of the images at the maximum L∞ budget.

### Findings

* **GA vs GP.**
  * GA makes small, smooth, image-specific perturbations (L2 ≈ 0.69) but needs about 4k queries per image.
  * GP's general program fools slightly more images (33% vs 26%) at roughly 2.3× the L2, and costs about 10× fewer queries per image.
* **The ensemble blocks GA transfer almost completely.** Against the soft ensemble, GA's success rate drops from 26% to 2%. GA perturbations fit the ResNet-9's own decision boundary, and the VGG and MobileNet members outvote it.
* **The ensemble barely blocks GP transfer** (33% → 28.6%). The checkerboard exploits a weakness that all three CNN architectures share.
* **Adaptive attacks recover part of the gap.** Attacking the ensemble directly gives 12.2% (GA) and 25.5% (GP).
  * Averaged over both attacks, the success rate falls by 14.2 points for transfer attacks and 10.6 points for adaptive attacks.
  * The ensemble does help, but less once the attacker targets it directly. It also costs about 3× the inference compute.
* **Limitations.** Single dataset, a single ε, a modest query budget, no adversarial training, and only an L∞ threat model.

### Examples

![Adversarial examples vs baseline](results/figures/examples_baseline.png)

![Summary](results/figures/summary_bars.png)

More figures are in [`results/figures/`](results/figures): GA convergence, query histogram, GP evolution, perturbation-norm histograms, and the confusion matrix.

## Reproduce

1. Open the notebook in Colab with the badge above, and select **Runtime → Change runtime type → T4 GPU**.
2. Run all cells. The full run takes about 45–60 minutes. Set `QUICK_MODE = True` for a pass of about 5 minutes.
3. Model weights are not stored in the repo. The notebook trains them (about 10 minutes on a T4) and caches them in `checkpoints/`.

```
pip install -r ../requirements.txt   # for running locally
```

## Repository layout

```
adversarial_robustness.ipynb   # full pipeline, with saved outputs
results/
  metrics.csv                  # main comparison table
  member_accuracy.csv          # each model's accuracy on each adversarial set
  summary.json                 # config + all metrics + GP programs
  discussion.md                # auto-generated discussion
  gp_best_program_*.txt        # readable GP programs
  adversarial_examples.pt      # GA/GP adversarial images (baseline and ensemble)
  attack_sets.pt               # indices of the fixed EVAL and GP_TRAIN test images
  figures/                     # all plots
```
