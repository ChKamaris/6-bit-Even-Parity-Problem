# 6-bit Even Parity Problem (XNOR)

Implementation of an Artificial Neural Network architecture solving the **6-bit Even Parity Problem (XNOR)**, <br> 
developed for the **Computational Intelligence** module at ECE DUTH.

## 📌 Problem Overview
In this implementation (**Even Parity / XNOR**), given a 6-bit binary sequence (out of 2<sup>6</sup> = 64 possible combinations),<br>
the network is trained to predict:
* `1` if the number of `1`s in the sequence is **even**.
* `0` if the number of `1`s in the sequence is **odd**.

**Example:**
* Input: `110000` → `1 ⊙ 1 ⊙ 0 ⊙ 0 ⊙ 0 ⊙ 0 = 1` (even `1`s) 
* Flipping one bit to `111000` → `1 ⊙ 1 ⊙ 1 ⊙ 0 ⊙ 0 ⊙ 0 = 0` (odd `1`s)
