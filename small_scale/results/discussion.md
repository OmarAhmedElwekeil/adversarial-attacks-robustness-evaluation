* **GA**: ASR 26.0% on the baseline → 2.0% when transferred to the soft ensemble → 12.2% when attacking the ensemble directly (adaptive). Mean L2: 0.685 vs 0.676; queries/img: 4,194 vs 4,700.
* **GP**: ASR 33.0% on the baseline → 28.6% when transferred to the soft ensemble → 25.5% when attacking the ensemble directly (adaptive). Mean L2: 1.606 vs 1.668; queries/img: 422 vs 370.
* **GA vs GP on the baseline:** GA 26.0% ASR (per-image optimisation, 4,194 queries/img) vs GP 33.0% ASR (one general program, 422 queries/img amortised). GA is stronger per image; GP gives a reusable attack that needs only one query per new image once evolved.
* **Clean accuracy:** baseline 90.75% vs soft ensemble 91.65% vs hard ensemble 91.46% on the full test set.

Average ASR reduction vs the baseline: 14.2% for transferred attacks and 10.6% for adaptive attacks. The ensemble improves robustness even against **adaptive** attacks under this budget, at the cost of ~3× inference compute.
