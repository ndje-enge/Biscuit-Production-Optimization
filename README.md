# 🍪 Biscuit Production Optimization

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-Complete-success.svg)]()

> Optimizing biscuit production using metaheuristic algorithms to maximize profit while respecting quality constraints.

---

## Overview

This project solves a **real-world manufacturing optimization problem** using three different metaheuristic algorithms:

- **Genetic Algorithm** (GA)
- **Simulated Annealing** (SA)
- **Differential Evolution** (DE)

### The Problem

A biscuit factory needs to cut biscuits from a 500-unit dough roll. The roll contains defects (class 'a', 'b', 'c'), and each biscuit type has different:
- **Size**: Length of the biscuit
- **Value**: Profit when sold
- **Defect tolerance**: Maximum allowed defects per class

**Goal**: Maximize total profit while ensuring:
- ✓ No overlapping biscuits
- ✓ Respecting defect thresholds
- ✓ Integer positions only

---

## Quick Start

### 1. Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn
```

### 2. Run in Google Colab
Open `Biscuit_Optimization.ipynb` in Google Colab and run all cells.


---

## 📊 Visualizations

### Defect Distribution on the Roll

![Defects Placement](Visualizations/Defects%20placement.png)

The plot shows all defects distributed across the 500-unit dough roll, with different colors for each defect class (a, b, c).

---

### Algorithm Convergence During Training

![Fitness Evolution](Visualizations/Fitness%20evolution%20during%20traning.png)

This visualization shows how each algorithm improves over time:
- **Genetic Algorithm** (Red): Steady improvement across generations
- **Simulated Annealing** (Cyan): Fast initial convergence
- **Differential Evolution** (Blue): Gradual but stable improvement

---

### Simulated Annealing Temperature Schedule

![Training Annealing](Visualizations/Training%20annealing.png)

Shows the temperature cooling schedule and its effect on solution acceptance in Simulated Annealing.

---

### Best Solution Visualization

![Best Biscuit Placement](Visualizations/Best%20biscuit%20placement%20Annealing.png)

Visual representation of the optimal biscuit placement:
- **Top plot**: Defects on the roll
- **Bottom plot**: Biscuits placed (colored by type)
- Gray biscuits indicate constraint violations

---

### Performance Comparison

![Execution Time and Value](Visualizations/Excecution%20time%20and%20value.png)

Comprehensive comparison of all three algorithms:
- **Left**: Solution quality (fitness value)
- **Middle**: Computational efficiency (execution time)
- **Right**: Quality vs Time trade-off

---

## 🎯 Results

| Algorithm | Best Value | Valid Biscuits | Execution Time |
|-----------|------------|----------------|----------------|
| **Genetic Algorithm** | 504 | 42 | ~283s |
| **Simulated Annealing** | 529 | 44 | ~59s |
| **Differential Evolution** | 220 | 18 | ~208s |

### Winner: **Simulated Annealing**
- Best solution quality (529)
- Fastest execution time (59s)
- Best quality/time ratio (8.96)

---

## 📁 Project Structure

```
AI Algorithm/
│
├── Biscuit_Optimization.ipynb ... Main notebook with all algorithms
├── defects.csv .................. Dataset (500 defects)
├── README.md .................... This file
│
└── Visualizations/ .............. Generated plots
    ├── Defects placement.png
    ├── Fitness evolution during traning.png
    ├── Training annealing.png
    ├── Best biscuit placement Annealing.png
    └── Excecution time and value.png
```

---

## Algorithm Details

### 1. Genetic Algorithm (GA)
- **Population size**: 50
- **Generations**: 200
- **Selection**: Tournament selection
- **Crossover**: Two-point crossover (rate: 0.8)
- **Mutation**: Position/type modification (rate: 0.2)
- **Elitism**: Best individual preserved

### 2. Simulated Annealing (SA)
- **Initial temperature**: 100
- **Cooling rate**: 0.995 (exponential)
- **Minimum temperature**: 0.1
- **Max iterations**: 10,000
- **Neighbor generation**: Modify, add, remove, or swap biscuits

### 3. Differential Evolution (DE)
- **Population size**: 50
- **Generations**: 200
- **Mutation factor (F)**: 0.8
- **Crossover rate (CR)**: 0.9
- **Strategy**: DE/rand/1
- **Encoding**: Continuous genome decoded to discrete solution


---

## Learn More

### Problem Type
This is a **combinatorial optimization problem** similar to:
- Bin packing problem
- Knapsack problem with defects
- Cutting stock problem

### Algorithms Used
- **Genetic Algorithm**: Population-based evolutionary approach
- **Simulated Annealing**: Physics-inspired local search
- **Differential Evolution**: Vector-based evolutionary strategy

---

## Conclusion

### Best Algorithm: **Simulated Annealing**

**Why?**
- Highest solution quality (529)
- Fastest execution (59s)
- Best balance between quality and time

**When to use each:**
- **GA**: When you need diverse solutions
- **SA**: When you want quick, high-quality results
- **DE**: When you have time for thorough exploration


---

## 📄 License

Academic project - November 2023