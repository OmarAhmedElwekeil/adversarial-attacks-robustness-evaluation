# Adversarial Attacks and Robustness Evaluation of Machine Learning Models

Machine Learning course individual project (Project A: Adversarial Machine Learning).

This project generates black-box adversarial examples with evolutionary methods, a **Genetic Algorithm (GA)** and **Genetic Programming (GP)**, and tests whether **ensemble learning** makes image classifiers more robust.

## Experiments

| Folder | Setup | Status |
|---|---|---|
| [`small_scale/`](small_scale/) | CIFAR-10, ResNet-9 baseline, ε = 8/255, 100 evaluation images, ensemble of 3 CNNs | Done, with results |
| [`large_scale/`](large_scale/) | CINIC-10, ResNet-18 baseline, ε ∈ {4, 8, 16}/255, 500 evaluation images, ensemble + adversarial training, white-box PGD reference | Done. ⚠️ The adversarial-training results are invalid because of a training bug ([details](large_scale/README.md#known-problem-adversarial-training)); a fix is planned |

### Small-scale headline results (ε = 8/255)

| Attack | Baseline ASR | Transferred to soft ensemble | Adaptive vs soft ensemble |
|---|---|---|---|
| GA | 26.0% | 2.0% | 12.2% |
| GP | 33.0% | 28.6% | 25.5% |

ASR is the attack success rate. See [`small_scale/README.md`](small_scale/README.md) for the full pipeline, metrics, evolved programs and figures.

### Large-scale headline results (CINIC-10, ε = 8/255, standard models)

| Attack | ASR vs baseline (ResNet-18) | ASR vs ensemble (soft) |
|---|---|---|
| GA | 47.2% | 32.7% |
| GP | 78.4% | 65.7% |
| PGD (white-box reference) | 99.6% | 98.2% |

See [`large_scale/README.md`](large_scale/README.md) for all ε values, the findings, and the adversarial-training issue.
