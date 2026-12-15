# Week 1 Submission Guidelines

**Deadline:** 20th EOD

For Git/PR submission steps (forking, cloning, folder naming, and PR title format), refer to the root [README.md](../README.md).

## General Notebook Requirements

- **Naming & Location:** Place your notebooks inside `Week1_submissions/<roll-number>_<name-with-no-spaces>/` as `task_1.ipynb` and `task_2.ipynb`.
- **Self-Contained & Reproducible:** Notebooks should run cleanly top-to-bottom (`Restart & Run All`).
- **Outputs Must Be Saved:** Every cell's output — training logs, accuracies, parameter counts, plots, and confusion matrices — must be visible in the saved `.ipynb` file.

---

## `task_1.ipynb` — MNIST Digit Recognition

- **Dataset:** MNIST handwritten digits (0–9) — [Kaggle MNIST as JPG](https://www.kaggle.com/datasets/scolianni/mnistasjpg)

### Expected Structure
1. **Setup & Data Exploration:** Imports, dataset loading, train/validation/test split, and sample images with labels.
2. **Baseline Model:** A simple neural network, training loop, loss/accuracy curves, and test accuracy.
3. **Experiments & Improvements *(Optional — earns brownie points)*:** Experiment with different architectures and hyperparameters (e.g., hidden layers, activations, learning rate, optimizer, batch size, regularization/dropout, or CNN vs. MLP) and compare results.
4. **Evaluation:** Final accuracy and confusion matrix (or sample predictions / misclassified examples).

---

## `task_2.ipynb` — CIFAR-10 Image Classification (Preprocessing & Hierarchical CNNs)

- **Dataset:** CIFAR-10 (32×32 RGB, 10 classes: **4 Vehicles** — `airplane`, `automobile`, `ship`, `truck`; **6 Animals** — `bird`, `cat`, `deer`, `dog`, `frog`, `horse`) via [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html), `torchvision.datasets.CIFAR10`, or `tf.keras.datasets.cifar10`.

### Expected Structure
1. **Setup & Data Loading:** Imports, dataset loading, class grouping (Vehicles vs. Animals), and sample visualizations.
2. **Part 1 — Importance of Preprocessing:**
   - **Raw / Unpreprocessed CNN:** Train directly on raw `0–255` pixel values (no scaling, normalization, or augmentation) and record training stability & accuracy.
   - **Preprocessed CNN:** Apply pixel scaling, channel-wise normalization, and data augmentation (or OpenCV contrast/denoising transforms) and show how training stability & accuracy improve.
   - **Bonus *(Optional)*:** Add synthetic lighting shifts or noise and test how OpenCV preprocessing helps recover performance.
3. **Part 2 — Normal CNN vs. CNN Router + Specialist CNNs:**
   - **Approach A (Normal CNN):** Single 10-class CNN trained directly on all CIFAR-10 classes.
   - **Approach B (CNN Router + 2 Specialist CNNs):** Binary CNN Router (Vehicle vs. Animal) routing each image to either a 4-class Vehicle CNN or a 6-class Animal CNN.
   - **Parameter Budget Verification (Required):** Explicitly print the parameter count of every model in the notebook.
     - No setup may exceed **1M active parameters**.
     - **Important:** **Active parameters and total parameters are different things and should not be confused.** For the router-based setup, `active parameters per image = Router + the selected Specialist CNN` (not `Router + Vehicle CNN + Animal CNN`, which is the total parameter count).
     - Keep active parameter counts nearly the same across Approach A and Approach B for a fair comparison.
4. **Comparison & Error Analysis (Required):**
   - Side-by-side comparison of overall accuracy and active parameter counts.
   - **Per-class confusion matrices** for both approaches.
   - **Router error propagation analysis:** Show how router misclassifications (Vehicle vs. Animal) propagate to the final 10-class predictions, and conclude which architecture performs better and why.

---

## Pre-Submission Checklist

- [ ] Folder is named `Week1_submissions/<roll-number>_<name-with-no-spaces>/`.
- [ ] Both `task_1.ipynb` and `task_2.ipynb` are present.
- [ ] All cells have been run cleanly and **all outputs are saved**.
- [ ] In `task_2.ipynb`, parameter counts are printed, active parameters (not total parameters) are ≤ 1M and matched across setups, and per-class confusion matrices + router error propagation analysis are included.
- [ ] PR title follows `Week 1 Submission: <roll-number>_<name-with-no-spaces>`.
