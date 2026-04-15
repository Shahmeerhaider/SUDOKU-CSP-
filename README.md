# 🧩 Sudoku Solver using CSP

## 📌 Project Overview

This project solves a Sudoku puzzle using **Constraint Satisfaction Problem (CSP)** techniques.
The solver ensures that all Sudoku rules are satisfied while filling the grid.

---

## 🎯 Objectives

* Model Sudoku as a CSP
* Apply AI techniques to solve it
* Analyze performance on different difficulty levels

---

## 🧠 CSP Formulation

* **Variables:** 81 cells (9×9 grid)
* **Domain:** Values from 1 to 9
* **Constraints:**

  * No repetition in rows
  * No repetition in columns
  * No repetition in 3×3 sub-grids

---

## ⚙️ Techniques Used

### ✔ Backtracking

* Tries values from 1–9
* Backtracks when a constraint is violated

### ✔ Forward Checking

* Prevents assigning values that will cause future conflicts

### ✔ AC-3 Algorithm

* Reduces domain before solving
* Improves efficiency

---

## 📂 Project Structure

```
sudoku-csp/
│
├── task2.ipynb
├── easy.txt
├── medium.txt
├── hard.txt
├── veryhard.txt
├── Sudoku_CSP_Report.docx
└── README.md
```

---

## ▶️ How to Run

1. Place all `.txt` files in the same folder as `solver.py`
2. Run the program:

```bash
python task.ipynb
```

3. Output will display:

   * Initial Grid
   * Solved Grid
   * Backtracking Calls
   * Failures

---



## 📊 Performance Analysis

| Difficulty | Backtracking Calls | Failures  |
| ---------- | ------------------ | --------- |
| Easy       | Low                | Very Low  |
| Medium     | Moderate           | Moderate  |
| Hard       | High               | High      |
| Very Hard  | Very High          | Very High |

---

## ✅ Conclusion

The Sudoku problem can be efficiently solved using CSP techniques.
Combining **AC-3 + Backtracking + Forward Checking** significantly improves performance.

---

## 👨‍💻 Author

* Name: Your Name
* Course: Artificial Intelligence
* Assignment: Sudoku as CSP

---
