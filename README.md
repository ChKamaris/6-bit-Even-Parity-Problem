# 6-bit Even Parity Problem (XNOR)

Implementation and comparative study of two Artificial Neural Network architectures for solving the **6-bit Even Parity Problem (XNOR)**, <br> 
as part of the **Computational Intelligence** module at ECE DUTH.

## 📌 Problem Overview
In this implementation (**Even Parity / XNOR**), given a 6-bit binary sequence (out of 2<sup>6</sup> = 64 possible combinations),<br>
the network is trained to predict:
* `1` if the number of `1`s in the sequence is **even**.
* `0` if the number of `1`s in the sequence is **odd**.

**Example:**
* Input: `110000` → `1 ⊙ 1 ⊙ 0 ⊙ 0 ⊙ 0 ⊙ 0 = 1` (even `1`s) 
* Flipping one bit to `111000` → `1 ⊙ 1 ⊙ 1 ⊙ 0 ⊙ 0 ⊙ 0 = 0` (odd `1`s)

# 🧠 Architectures Compared

To investigate generalization to unseen parity combinations, two distinct TensorFlow/Keras architectures were trained
<br> under identical conditions (**50 training samples / 14 unseen test samples**, `seed = 42`):

### 1. Unified MLP (Baseline)
A standard feedforward neural network that receives all 6 input bits simultaneously, without any inductive bias.
* **Input:** `6` units
* **Hidden Layers:** `Dense(32, tanh)` → `Dense(16, tanh)` → `Dense(8, tanh)`
* **Output:** `Dense(1, sigmoid)`

### 2. Hierarchical Modular Network (Proposed)
A divide-and-conquer architecture that decomposes the 6-bit input into three 2-bit pairs and uses **auxiliary supervision** during training:
* **Stage 1 — 3 Parallel XOR Subnetworks:** Each branch processes a pair of input bits (`Input(2)` → `Dense(8, tanh)` → `Dense(1, sigmoid)`) <br>
  to compute pairwise XOR parity (`pair1`, `pair2`, `pair3`).
* **Stage 2 — XNOR Aggregation Network:** Concatenates the outputs of the three subnetworks (`Concatenate(3)`) → `Dense(16, tanh)` <br> → `Dense(8, tanh)` → `Dense(1, sigmoid)` to produce the final parity prediction (`parity`).
* **Multi-Task Loss:** Weighted Binary Cross-Entropy (`1.0` for final `parity`, `0.3` for each auxiliary `pair` output).

---

## 📊 Experimental Results

### 1. Classification Accuracy Comparison

| Architecture | Unseen Test Set (14) | Full Truth Table (64) | Generalization |
| :--- | :---: | :---: | :---: |
| **Unified MLP (Baseline)** | 6 / 14 (**42.86%**) | 31 / 64 (**48.44%**) | ❌ Poor (Overfitting) |
| **Hierarchical Modular Network** | **14 / 14 (100.00%)** | **64 / 64 (100.00%)** | ✅ **Perfect (100%)** |
 
* **Individual XOR Subnetworks:**  Each of the three subnetworks (`Pair 1`, `Pair 2`, and `Pair 3`)<br>
 achieved **100.00% classification accuracy** across all 64 possible input combinations.

### 2. Single-Bit Flip & Probability Symmetry Validation (Hierarchical Model)
To verify that flipping any single input bit (`Bit 1` through `Bit 6`) consistently inverts the network's output across all 64 possible inputs, two metrics were evaluated:
* **Output Flip Accuracy:** Checks whether the predicted binary class is inverted after a single-bit flip (`ŷ(x') = 1 - ŷ(x)`).
* **Probability Symmetry Error:** Measures how closely the raw output probabilities satisfy `p(x') = 1 - p(x)`.

| Flipped Bit | Binary Flip Inversion | Mean Absolute Symmetry Error | Max Symmetry Error |
| :--- | :---: | :---: | :---: |
| **Bit 1** | 64 / 64 (**100.00%**) | `0.000007` | `0.000009` |
| **Bit 2** | 64 / 64 (**100.00%**) | `0.000007` | `0.000009` |
| **Bit 3** | 64 / 64 (**100.00%**) | `0.000007` | `0.000009` |
| **Bit 4** | 64 / 64 (**100.00%**) | `0.000007` | `0.000009` |
| **Bit 5** | 64 / 64 (**100.00%**) | `0.000002` | `0.000004` |
| **Bit 6** | 64 / 64 (**100.00%**) | `0.000002` | `0.000004` |
| **Overall** | **384 / 384 (100.00%)** | **`0.000005`** | **`0.000009`** |

### 🔍 Technical Observation
The two validation metrics capture different aspects of the network's behavior:
* **Output Flip Accuracy** evaluates whether the thresholded binary predictions (`0` or `1`) obey the parity inversion property.
* **Probability Symmetry Error** evaluates whether the raw sigmoid probabilities exhibit approximately the same symmetry (`p(x') = 1 - p(x)`).

### 💡 Key Takeaway
* **Limitations of Standard MLPs:** Since flipping any single input bit always inverts the target output, a standard MLP trained on **50 / 64** samples tends to memorize training patterns, resulting in near-random performance (**~50%**) on unseen combinations.
* **Advantage of Hierarchical Decomposition:** The proposed architecture introduces the inductive bias needed to learn the underlying Boolean parity function, achieving **100% generalization accuracy** and a near-zero probability symmetry error (**5 × 10<sup>-6</sup>**).

