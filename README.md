# Empirical Analysis of Search Structures

**Course:** Algorithm Design and Analysis  
**Assignment:** Programming Assignment 3  
**Student ID:** ST126687

## 📋 Overview

This project implements and empirically analyzes three fundamental data structures:
- **Binary Search Tree (BST)**
- **Red-Black Tree** (Self-balancing BST)
- **Hash Table** (with chaining)

The goal is to compare their performance under different input patterns and verify theoretical time complexity predictions.

## 🎯 Objectives

1. Implement Insert(x) and Search(x) operations for all three structures
2. Test with multiple dataset sizes (1K, 10K, 100K elements)
3. Evaluate performance under different input patterns:
   - Random input
   - Sorted input (adversarial for BST)
   - Adversarial input
4. Measure and compare:
   - Insertion time
   - Search time
   - Tree height (for BST and Red-Black Tree)
   - Collision statistics (for Hash Table)

## 📁 Project Structure

```
assignment3_st126687/
│
├── analysis.py            
├── analysis_complete.png          # Performance visualizations
├── analysis_report.txt            # Detailed findings
├── README.md                      # This file
└── .gitignore                     # Git ignore rules
```

## 🚀 How to Run

### Requirements
```bash
pip install matplotlib numpy
```

### Run the Analysis

```bash
python analysis.py
```

## 📊 Key Results

### BST Performance Degradation (n=10,000)

| Input Pattern | Insert Time | Height | Performance |
|---------------|-------------|--------|-------------|
| Random        | 0.013s      | 31     | ✅ O(log n) |
| Sorted        | 6.676s      | 10,000 | ⚠️ O(n)    |
| **Degradation** | **495x slower!** | **n** | **Worst case confirmed** |

### Red-Black Tree Consistency

| Input Pattern | Insert Time | Height | Performance |
|---------------|-------------|--------|-------------|
| Random        | 0.018s      | 16     | ✅ O(log n) |
| Sorted        | 0.025s      | 24     | ✅ O(log n) |
| **Difference** | **1.4x**   | **< 2log(n)** | **Guaranteed!** |

### Hash Table Performance

| Input Pattern | Insert Time | Avg Chain | Performance |
|---------------|-------------|-----------|-------------|
| Random        | 0.003s      | 1.21      | ✅ O(1)    |
| Sorted        | 0.002s      | 1.00      | ✅ O(1)    |

## 🔬 Analysis & Findings

### 1. BST Worst-Case Behavior
- ✅ **Theory Confirmed:** BST degrades to O(n) on sorted input
- **Height = n:** Tree becomes a linked list
- **495x slower** than random input at n=10,000

### 2. Red-Black Tree Guarantees
- ✅ **Theory Confirmed:** Maintains O(log n) for all inputs
- **Height ≤ 2·log₂(n+1):** Always within theoretical bound
- **Consistent performance** regardless of input pattern

### 3. Hash Table Efficiency
- ✅ **Theory Confirmed:** O(1) average-case performance
- **Low collision rate:** 17% with good hash function
- **Fastest structure** for both insert and search operations

## 📈 Performance Comparison

### Best Case (Random Input)
🥇 **Hash Table** - Fastest (O(1))  
🥈 **BST** - Good (O(log n))  
🥉 **Red-Black Tree** - Slightly slower (O(log n) with balancing overhead)

### Worst Case (Sorted Input)
🥇 **Hash Table** - Fastest (O(1))  
🥈 **Red-Black Tree** - Consistent (O(log n))  
🥉 **BST** - Terrible (O(n)) ⚠️

## 💡 Practical Implications

### When to use each structure:

**Hash Table:**
- ✅ Need fastest possible lookups
- ✅ Don't need sorted order
- ❌ Can't do range queries

**Red-Black Tree:**
- ✅ Need guaranteed O(log n) performance
- ✅ Need sorted traversal
- ✅ Input pattern unknown/adversarial
- ✅ Need range queries

**BST (Plain):**
- ⚠️ Only if input is guaranteed random
- ❌ **Never use for sorted/nearly-sorted data**

## 📚 Implementation Details

### Binary Search Tree
- Simple recursive/iterative insertion
- No balancing
- Height can degrade to n

### Red-Black Tree
- Self-balancing through:
  - Color properties (Red/Black nodes)
  - Rotations (left/right)
  - Recoloring after insertion
- Guarantees height ≤ 2·log₂(n+1)

### Hash Table
- Hash function: `h(k) = k mod table_size`
- Collision resolution: Chaining
- Load factor affects performance

## 🎓 Learning Outcomes

1. **Theoretical complexity translates to real performance**
   - O(n) worst case isn't just theory - it's measurable!

2. **Self-balancing is worth the overhead**
   - Red-Black Tree's balancing cost is minimal compared to degradation protection

3. **Input patterns matter significantly**
   - Same algorithm: O(log n) or O(n) depending on input

4. **Trade-offs are real**
   - Hash Table: Fast but no ordering
   - Red-Black Tree: Guaranteed + ordered
   - BST: Simple but risky

## 👤 Author

**Student ID:** ST126687  
**Course:** Algorithm Design and Analysis  

## 📄 License

This project is submitted as part of academic coursework.

---
