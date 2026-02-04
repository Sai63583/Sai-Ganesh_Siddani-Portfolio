1. Implement assignment problem using Brute Force method
The brute force method involves generating all possible permutations of task-worker assignments and calculating the cost of each permutation. The permutation with the lowest cost is then selected as the optimal solution.
Here's an implementation of the Brute Force method for solving the Assignment Problem in Python:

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
n = int(input("Enter number of workers/tasks: "))
cost_matrix = []
print("Enter the cost matrix:")
for i in range(n):
    row = list(map(int, input().split()))
    cost_matrix.append(row)
assignment, min_cost = brute_force_assignment(cost_matrix)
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
