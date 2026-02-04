# Assignment Problem Using Brute Force Method

## 📌 Overview
The **Assignment Problem** is a fundamental combinatorial optimization problem where the objective is to assign *n* workers to *n* tasks such that each worker is assigned exactly one task and the total cost of assignment is minimized.

This project implements the Assignment Problem using the **Brute Force method** in Python.

---

## 🔍 Brute Force Method Explanation
The brute force approach solves the problem by:
1. Generating **all possible permutations** of task assignments.
2. Calculating the **total cost** for each permutation.
3. Selecting the permutation with the **minimum cost** as the optimal solution.

Although this method guarantees the optimal solution, it is computationally expensive and suitable only for **small input sizes**.

---

## 🛠️ Algorithm Steps
1. Input the number of workers/tasks.
2. Input the cost matrix.
3. Generate all possible permutations of task assignments.
4. Calculate the cost for each permutation.
5. Identify the permutation with the minimum cost.
6. Display the optimal assignment and minimum cost.

---

## 💻 Python Implementation

```python
import itertools

def brute_force_assignment(cost_matrix):
    n = len(cost_matrix)
    assignments = itertools.permutations(range(n))

    min_cost = float('inf')
    optimal_assignment = None

    for assignment in assignments:
        cost = sum(cost_matrix[i][j] for i, j in enumerate(assignment))
        if cost < min_cost:
            min_cost = cost
            optimal_assignment = assignment

    return optimal_assignment, min_cost


# Input section
n = int(input("Enter number of workers/tasks: "))
cost_matrix = []

print("Enter the cost matrix:")
for i in range(n):
    row = list(map(int, input().split()))
    cost_matrix.append(row)

# Function call
assignment, min_cost = brute_force_assignment(cost_matrix)

# Output section
print("\nOptimal Assignment:")
for i, j in enumerate(assignment):
    print(f"Worker {i} → Task {j}")

print("Minimum Cost:", min_cost)


output -
Enter number of workers/tasks: 3
Enter the cost matrix:
123
456
789
Optimal Assignment:
Worker 0 ->Task 0
Worker 1 → Task 1
Worker 2 → Task 2
Minimum Cost:15
