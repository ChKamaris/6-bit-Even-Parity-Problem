# 6-Bit Parity Problem: MLP vs. LSTM

Implementation and performance comparison of two Artificial Neural Network architectures solving the **6-bit Parity Problem**, <br> 
developed for the **Computational Intelligence** module at ECE DUTH.

## 📌 Problem Overview
The parity problem generalizes the classic XOR logic gate to N bits. Applying the XOR operation successively across a 6-bit sequence,
<br> b<sub>1</sub> ⊕ b<sub>2</sub> ⊕ b<sub>3</sub> ⊕ b<sub>4</sub> ⊕ b<sub>5</sub> ⊕ b<sub>6</sub> <br>
produces 1 if the number of 1s is odd and 0 if it is even.

In this implementation (**Even Parity / XNOR**), given a 6-bit binary sequence (out of 2<sup>6</sup> = 64 possible combinations), the network is trained to predict the complement:
* `1` if the number of `1`s in the sequence is **even**.
* `0` if the number of `1`s in the sequence is **odd**.

**Example:**
* Input: `110000` → `1 ⊕ 1 ⊕ 0 ⊕ 0 ⊕ 0 ⊕ 0 = 0` (even `1`s) ⇒ Target: **`1`**
* Flipping one bit to `111000` → `1 ⊕ 1 ⊕ 1 ⊕ 0 ⊕ 0 ⊕ 0 = 1` (odd `1`s) ⇒ Target: **`0`**

