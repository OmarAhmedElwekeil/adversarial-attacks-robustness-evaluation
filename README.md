# Adversarial Attacks and Robustness Evaluation of Machine Learning Models

Machine Learning course individual project (Project A: Adversarial Machine Learning).

This project generates black-box adversarial examples with evolutionary methods, a **Genetic Algorithm (GA)** and **Genetic Programming (GP)**, and tests whether **ensemble learning** makes image classifiers more robust.

## Experiments

| Folder | Setup | Status |
|---|---|---|
| [`small_scale/`](small_scale/) | CIFAR-10, ResNet-9 baseline, ε = 8/255, 100 evaluation images, ensemble of 3 CNNs | Done, with results |
| `large_scale/` | Larger dataset, stronger models, several ε values, adversarial training, more evaluation images | Planned |

### Small-scale headline results (ε = 8/255)

| Attack | Baseline ASR | Transferred to soft ensemble | Adaptive vs soft ensemble |
|---|---|---|---|
| GA | 26.0% | 2.0% | 12.2% |
| GP | 33.0% | 28.6% | 25.5% |

ASR is the attack success rate. See [`small_scale/README.md`](small_scale/README.md) for the full pipeline, metrics, evolved programs and figures.
