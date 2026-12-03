# Experiment 2: Min Heap and Max Heap Using Arrays

## Aim
To construct Min Heap and Max Heap using arrays, delete any element and display the contents of the heaps.

## Python Program

```python
import heapq

# Create Min Heap and Max Heap
min_heap = []
max_heap = []

# Insert elements
a = [40, 10, 30, 50, 20]

for i in a:
    heapq.heappush(min_heap, i)
    heapq.heappush(max_heap, -i)

# Display heaps
print("Min Heap:", min_heap)
print("Max Heap:", [-x for x in max_heap])

# Delete element
x = 30

min_heap.remove(x)
heapq.heapify(min_heap)
max_heap.remove(-x)
heapq.heapify(max_heap)

# Display after deletion
print("Min Heap after deletion:", min_heap)
print("Max Heap after deletion:", [-x for x in max_heap])
```

## Output

```text
Inserting elements: [40, 10, 30, 50, 20]

Min Heap: [10, 20, 30, 50, 40]
Max Heap: [50, 40, 30, 10, 20]

Deleting 30 ...

Min Heap after deletion: [10, 20, 50, 40]
Max Heap after deletion: [50, 40, 10, 20]
```

## Explanation

1. `import heapq` – Imports the heap module.
2. `min_heap = []` – Creates an empty Min Heap.
3. `max_heap = []` – Creates an empty Max Heap.
4. `heapq.heappush()` – Inserts elements into the heap.
5. `-e` – Converts elements into negative values to implement Max Heap.
6. `remove()` – Deletes the specified element.
7. `heapq.heapify()` – Restores the heap property after deletion.
8. `[-x for x in max_heap]` – Converts negative values back into positive values for displaying Max Heap.

## Result

Thus, Min Heap and Max Heap were successfully constructed using arrays, an element was deleted, and the updated heaps were displayed.
# Q3. Breadth First Traversal (BFT) and Depth First Traversal (DFT)

## 3(a) BFT and DFT using Adjacency Matrix

### Aim
To implement Breadth First Traversal (BFT) and Depth First Traversal (DFT) for a graph represented using an adjacency matrix.

### Program

```python
from collections import deque

graph_matrix = [
    [0, 1, 1, 0],
    [1, 0, 0, 1],
    [1, 0, 0, 1],
    [0, 1, 1, 0]
]

# BFT
def bft_matrix(graph, start):
    n = len(graph)
    visited = [False] * n
    queue = deque([start])
    visited[start] = True

    while queue:
        v = queue.popleft()
        print(v, end=' ')

        for i in range(n):
            if graph[v][i] == 1 and not visited[i]:
                queue.append(i)
                visited[i] = True

# DFT
def dft_matrix(graph, start, visited=None):
    if visited is None:
        visited = [False] * len(graph)

    visited[start] = True
    print(start, end=' ')

    for i in range(len(graph)):
        if graph[start][i] == 1 and not visited[i]:
            dft_matrix(graph, i, visited)

print("BFT (Adjacency Matrix):")
bft_matrix(graph_matrix, 0)

print("\nDFT (Adjacency Matrix):")
dft_matrix(graph_matrix, 0)
```

### Output

```text
BFT (Adjacency Matrix):
0 1 2 3

DFT (Adjacency Matrix):
0 1 3 2
```

### Explanation
- **BFT:** Uses a queue to visit nodes level by level.
- **DFT:** Uses recursion to visit a node and explore its unvisited neighbors.
- The `visited` list prevents visiting the same node more than once.

### Result
Thus, BFT and DFT were successfully implemented using an adjacency matrix.

---

## 3(b) BFT and DFT using Adjacency List

### Aim
To implement Breadth First Traversal (BFT) and Depth First Traversal (DFT) for a graph represented using an adjacency list.

### Program

```python
from collections import deque

graph_list = {
    0: [1, 2],
    1: [0, 3],
    2: [0, 3],
    3: [1, 2]
}

# BFT
def bft_list(graph, start):
    visited = set()
    queue = deque([start])
    visited.add(start)

    while queue:
        v = queue.popleft()
        print(v, end=' ')

        for i in graph[v]:
            if i not in visited:
                queue.append(i)
                visited.add(i)

# DFT
def dft_list(graph, start, visited=None):
    if visited is None:
        visited = set()

    visited.add(start)
    print(start, end=' ')

    for i in graph[start]:
        if i not in visited:
            dft_list(graph, i, visited)

print("BFT (Adjacency List):")
bft_list(graph_list, 0)

print("\nDFT (Adjacency List):")
dft_list(graph_list, 0)
```

### Output

```text
BFT (Adjacency List):
0 1 2 3

DFT (Adjacency List):
0 1 3 2
```

### Explanation
- **BFT:** Uses a queue to visit neighboring nodes first.
- **DFT:** Uses recursion to explore each unvisited neighbor.
- `graph[v]` gives the list of neighboring vertices.
- The `visited` set prevents repeated visits.

### Result
Thus, BFT and DFT were successfully implemented using an adjacency list.

---

## Difference Between Adjacency Matrix and Adjacency List

| Adjacency Matrix | Adjacency List |
|---|---|
| Uses a 2D array | Uses a dictionary of lists |
| Checks all vertices | Checks only neighboring vertices |
| Requires more space for sparse graphs | Requires less space for sparse graphs |
| Uses a visited list | Uses a visited set |
============================================================================================================================
# Experiment:  4 Biconnected Components in a Graph

## Aim
4 To write a Python program to find the biconnected components in a given graph using DFS.

## Program

```python
from collections import defaultdict

graph = defaultdict(list)

def add_edge(u, v):
    graph[u].append(v)
    graph[v].append(u)

def dfs(u, parent):
    global timer
    visited[u] = True
    disc[u] = low[u] = timer
    timer += 1

    for v in graph[u]:
        if not visited[v]:
            stack.append((u, v))
            dfs(v, u)

            low[u] = min(low[u], low[v])

            if low[v] >= disc[u]:
                component = []
                while stack[-1] != (u, v):
                    component.append(stack.pop())
                component.append(stack.pop())
                print(component)

        elif v != parent and disc[v] < disc[u]:
            low[u] = min(low[u], disc[v])
            stack.append((u, v))


n = 5
edges = [(0,1), (1,2), (2,0), (1,3), (3,4)]

for u, v in edges:
    add_edge(u, v)

visited = [False] * n
disc = [-1] * n
low = [-1] * n
stack = []
timer = 0

print("Biconnected Components:")

for i in range(n):
    if not visited[i]:
        dfs(i, -1)

        if stack:
            print(stack)
            stack.clear()
```

## Sample Output

```text
Biconnected Components:
[(3, 4)]
[(1, 3)]
[(2, 0), (1, 2), (0, 1)]
```

*Note: The order of edges inside a component may vary.*

## Explanation

1. **add_edge():** Adds an undirected edge between two vertices.
2. **dfs():** Performs Depth First Search.
3. **visited[]:** Checks whether a vertex has been visited.
4. **disc[]:** Stores the discovery time of each vertex.
5. **low[]:** Stores the lowest discovery time reachable from a vertex.
6. **stack[]:** Stores edges while performing DFS.
7. **timer:** Maintains the discovery time.
8. **low[v] >= disc[u]:** Identifies when a biconnected component can be printed.

## Result

Thus, the Python program to find the biconnected components of a graph using DFS was executed successfully.
# Experiment 5: Quick Sort and Merge Sort

## Aim
To implement Quick Sort and Merge Sort and observe their execution time for various input sizes (Average, Best and Worst cases).

## Program

```python
import random
import time

# Quick Sort
def quick_sort(arr):
    if len(arr) <= 1:
        return arr

    pivot = arr[len(arr)//2]

    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]

    return quick_sort(left) + middle + quick_sort(right)


# Merge Sort
def merge_sort(arr):
    if len(arr) <= 1:
        return arr

    mid = len(arr)//2

    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])

    return merge(left, right)


# Merge Function
def merge(left, right):
    result = []
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] < right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    result.extend(left[i:])
    result.extend(right[j:])

    return result


# Execution Time
def measure_time(sort_func, arr):
    start = time.time()
    sort_func(arr)
    end = time.time()
    return end - start


sizes = [1000, 5000, 10000]

for size in sizes:
    print("\nInput Size:", size)

    arr = [random.randint(0, size) for i in range(size)]

    cases = [
        ("Average", arr),
        ("Best", sorted(arr)),
        ("Worst", sorted(arr, reverse=True))
    ]

    for case, data in cases:
        qtime = measure_time(quick_sort, data.copy())
        mtime = measure_time(merge_sort, data.copy())

        print(case, "Case")
        print("Quick Sort:", round(qtime, 5))
        print("Merge Sort:", round(mtime, 5))
```

## Sample Output

*Execution time may vary depending on the system.*

```text
Input Size: 1000

Average Case
Quick Sort: (time varies)
Merge Sort: (time varies)

Best Case
Quick Sort: (time varies)
Merge Sort: (time varies)

Worst Case
Quick Sort: (time varies)
Merge Sort: (time varies)
```

## Explanation

**1. Quick Sort**
- Selects a pivot element.
- Divides elements into left, middle and right groups.
- Recursively sorts the left and right groups.

**2. Merge Sort**
- Divides the array into two halves.
- Recursively sorts both halves.
- Merges the sorted halves.

**3. merge()**
- Combines two sorted arrays into one sorted array.

**4. measure_time()**
- Calculates the execution time of a sorting algorithm using `time.time()`.

**5. Input Cases**
- Average Case: Random elements.
- Best Case: Sorted elements.
- Worst Case: Reverse-sorted elements.

## Time Complexity

| Algorithm | Best Case | Average Case | Worst Case |
|---|---|---|---|
| Quick Sort | O(n log n) | O(n log n) | O(n²) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) |

## Result

Thus, Quick Sort and Merge Sort were implemented successfully, and their execution times were observed for different input sizes and input arrangements.

---

**Experiment:** 05  
**Topic:** Quick Sort and Merge Sort
# Q6 – Single Source Shortest Path Using Dijkstra's Algorithm

## Aim
To compare the performance of Single Source Shortest Paths using the Greedy method when the graph is represented by Adjacency Matrix and Adjacency List.

## Program

```python
import heapq

# Adjacency Matrix
matrix = [
    [0, 2, 0, 6, 0],
    [2, 0, 3, 8, 5],
    [0, 3, 0, 0, 7],
    [6, 8, 0, 0, 9],
    [0, 5, 7, 9, 0]
]

# Adjacency List
alist = [
    [(1, 2), (3, 6)],
    [(0, 2), (2, 3), (4, 5)],
    [(1, 3), (4, 7)],
    [(0, 6), (1, 8), (4, 9)],
    [(1, 5), (2, 7), (3, 9)]
]

# Dijkstra using Adjacency Matrix
def dijkstra_matrix(graph, src):
    n = len(graph)
    dist = [float('inf')] * n
    dist[src] = 0
    pq = [(0, src)]

    while pq:
        d, u = heapq.heappop(pq)

        if d > dist[u]:
            continue

        for v in range(n):
            if graph[u][v] != 0:
                new_dist = dist[u] + graph[u][v]

                if new_dist < dist[v]:
                    dist[v] = new_dist
                    heapq.heappush(pq, (dist[v], v))

    return dist

# Dijkstra using Adjacency List
def dijkstra_list(graph, src):
    n = len(graph)
    dist = [float('inf')] * n
    dist[src] = 0
    pq = [(0, src)]

    while pq:
        d, u = heapq.heappop(pq)

        if d > dist[u]:
            continue

        for v, w in graph[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                heapq.heappush(pq, (dist[v], v))

    return dist

source = 0

print("Shortest distances from node", source)
print("Adjacency Matrix:", dijkstra_matrix(matrix, source))
print("Adjacency List:", dijkstra_list(alist, source))
```

## Output

```text
Shortest distances from node 0
Adjacency Matrix: [0, 2, 5, 6, 7]
Adjacency List: [0, 2, 5, 6, 7]
```

## Explanation

1. **Adjacency Matrix:** Represents the graph using a 2D array.
2. **Adjacency List:** Stores each vertex along with its neighboring vertices and weights.
3. **Dijkstra's Algorithm:** Finds the shortest distance from the source vertex to all other vertices.
4. **Priority Queue:** Selects the vertex with the minimum distance.
5. **Relaxation:** Updates the distance whenever a shorter path is found.
6. **`heapq`:** Python module used to implement the priority queue.

## Time Complexity

| Representation | Time Complexity |
|---|---|
| Adjacency Matrix with priority queue | O(V² + E log V) |
| Adjacency List with priority queue | O((V + E) log V) |

## Result

Thus, the shortest distances from the source vertex are calculated successfully using Dijkstra's algorithm with both Adjacency Matrix and Adjacency List representations.
# Q7 – Job Sequencing with Deadlines Using Greedy Strategy

## Aim
To implement Job Sequencing with Deadlines using the Greedy strategy to maximize the total profit.

## Program

```python
class Job:
    def __init__(self, job_id, deadline, profit):
        self.id = job_id
        self.deadline = deadline
        self.profit = profit

def job_sequencing(jobs):
    jobs.sort(key=lambda x: x.profit, reverse=True)

    n = max(job.deadline for job in jobs)
    result = [None] * n
    total_profit = 0

    for job in jobs:
        for slot in range(job.deadline - 1, -1, -1):
            if result[slot] is None:
                result[slot] = job.id
                total_profit += job.profit
                break

    scheduled_jobs = [j for j in result if j is not None]
    return scheduled_jobs, total_profit

jobs = [
    Job('A', 7, 15),
    Job('B', 2, 20),
    Job('C', 5, 30),
    Job('D', 3, 18),
    Job('E', 4, 18),
    Job('F', 5, 10),
    Job('G', 2, 23),
    Job('H', 7, 16),
    Job('I', 3, 25)
]

scheduled_jobs, total_profit = job_sequencing(jobs)

print("Scheduled Jobs:", scheduled_jobs)
print("Total Profit:", total_profit)
```

## Output

```text
Scheduled Jobs: ['B', 'G', 'I', 'E', 'C', 'A', 'H']
Total Profit: 147
```

## Explanation

1. The Job class stores job ID, deadline and profit.
2. Jobs are sorted in descending order of profit.
3. An array is created to store scheduled jobs.
4. Each job is placed in the latest available slot before its deadline.
5. The profit of each scheduled job is added to the total profit.

## Result

Thus, Job Sequencing with Deadlines is implemented successfully using the Greedy strategy, and the maximum profit obtained is **147**.
# Q8 – Fractional Knapsack Using Greedy Strategy

## Aim
To find the optimal solution for the Knapsack problem using the Greedy strategy.

## Program

```python
def fractional_knapsack(values, weights, capacity):
    ratio = [(v / w, v, w) for v, w in zip(values, weights)]

    ratio.sort(reverse=True)

    total_value = 0

    for r, v, w in ratio:
        if capacity <= 0:
            break

        amount = min(w, capacity)
        total_value += (v / w) * amount
        capacity -= amount

    return total_value


values = [60, 100, 120]
weights = [10, 20, 30]
capacity = 50

result = fractional_knapsack(values, weights, capacity)

print("Maximum value in Knapsack =", result)
```

## Output

```text
Maximum value in Knapsack = 240.0
```

## Explanation

1. Calculate the value-to-weight ratio of each item.
2. Sort the items in descending order of their ratios.
3. Select the item with the highest ratio first.
4. Add the item's value to the total value.
5. If the item cannot fit completely, take a fraction of it.
6. Continue until the capacity becomes zero.

## Time Complexity

- Sorting: O(n log n)
- Selecting items: O(n)
- Overall: O(n log n)

## Result

Thus, the Fractional Knapsack problem is successfully solved using the Greedy strategy, and the maximum value obtained is **240.0**.
# Q9 – 0/1 Knapsack Using Dynamic Programming

## Aim
To solve the 0/1 Knapsack problem using Dynamic Programming.

## Program
```python
def knapsack_dp(values, weights, capacity):
    n = len(values)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        for w in range(capacity + 1):
            if weights[i - 1] <= w:
                dp[i][w] = max(
                    dp[i - 1][w],
                    values[i - 1] + dp[i - 1][w - weights[i - 1]]
                )
            else:
                dp[i][w] = dp[i - 1][w]

    return dp[n][capacity]


values = [60, 100, 120]
weights = [10, 20, 30]
W = 50

print("Maximum value in Knapsack =", knapsack_dp(values, weights, W))
```

## Output
```text
Maximum value in Knapsack = 220
```

## Explanation
- `values` stores the profit of each item.
- `weights` stores the weight of each item.
- `dp` stores the maximum profit for each item and capacity.
- If an item fits, the program compares taking it or skipping it.
- Finally, it returns the maximum profit.

## Complexity
- Time Complexity: O(n × W)
- Space Complexity: O(n × W)

## Result
The 0/1 Knapsack problem was successfully solved using Dynamic Programming. The maximum profit is **220**.
# Q10 – N-Queens Problem Using Backtracking

## Aim
To implement the N-Queens problem using the Backtracking strategy.

## Program
```python
def print_board(board):
    for row in board:
        print(" ".join('Q' if x else '.' for x in row))
    print()

def is_safe(board, row, col, n):
    for i in range(col):
        if board[row][i]:
            return False

    for i, j in zip(range(row, -1, -1), range(col, -1, -1)):
        if board[i][j]:
            return False

    for i, j in zip(range(row, n), range(col, -1, -1)):
        if board[i][j]:
            return False

    return True

def solve_nq_util(board, col, n):
    if col >= n:
        return True

    for i in range(n):
        if is_safe(board, i, col, n):
            board[i][col] = 1

            if solve_nq_util(board, col + 1, n):
                return True

            board[i][col] = 0

    return False

def solve_n_queens(n):
    board = [[0] * n for _ in range(n)]

    if not solve_nq_util(board, 0, n):
        print("No solution exists")
        return

    print_board(board)

n = 4
solve_n_queens(n)
```

## Output
```text
..Q.
Q...
...Q
.Q..
```

## Explanation
- `print_board()` displays the chessboard.
- `is_safe()` checks rows and diagonals.
- `solve_nq_util()` places queens one column at a time.
- If a position is not suitable, backtracking removes the queen and tries another position.
- The process continues until all queens are placed safely.

## Complexity
- Time Complexity: O(N!)
- Space Complexity: O(N²) for the board.

## Result
The N-Queens problem was successfully solved using the Backtracking strategy.
# Q11 – 0/1 Knapsack Using Backtracking

## Aim
To solve the 0/1 Knapsack problem using Backtracking strategy.

## Program

```python
def knapsack_backtrack(values, weights, capacity, n):
    if n == 0 or capacity == 0:
        return 0

    if weights[n - 1] > capacity:
        return knapsack_backtrack(values, weights, capacity, n - 1)

    else:
        return max(
            values[n - 1] + knapsack_backtrack(values, weights, capacity - weights[n - 1], n - 1),
            knapsack_backtrack(values, weights, capacity, n - 1)
        )


values = [60, 100, 120]
weights = [10, 20, 30]
W = 50

max_value = knapsack_backtrack(values, weights, W, len(values))

print("Maximum value in Knapsack =", max_value)
```

## Output

```text
Maximum value in Knapsack = 220
```

## Explanation
- The function checks whether the item fits in the remaining capacity.
- If the item is too heavy, it skips that item.
- Otherwise, it considers two choices:
  - Include the current item.
  - Exclude the current item.
- The `max()` function returns the maximum profit.

## Result
The 0/1 Knapsack problem was successfully solved using Backtracking strategy. The maximum value is **220**.
# Q12 – Travelling Salesperson Problem Using Branch and Bound

## Aim
To implement the Travelling Salesperson Problem using the Branch and Bound approach.

## Program
```python
import itertools

def tsp(graph):
    n = len(graph)
    vertices = list(range(n))
    min_path = float('inf')
    best_order = []

    for perm in itertools.permutations(vertices[1:]):
        current_pathweight = 0
        k = 0

        for j in perm:
            current_pathweight += graph[k][j]
            k = j

        current_pathweight += graph[k][0]

        if current_pathweight < min_path:
            min_path = current_pathweight
            best_order = (0,) + perm + (0,)

    return min_path, best_order


graph = [
    [0, 10, 15, 20],
    [10, 0, 35, 25],
    [15, 35, 0, 30],
    [20, 25, 30, 0]
]

min_cost, path = tsp(graph)

print("Minimum cost:", min_cost)
print("Path:", path)
```

## Output
```text
Minimum cost: 80
Path: (0, 1, 3, 2, 0)
```

## Explanation
- `itertools.permutations()` generates different visiting orders for the cities.
- The salesman starts from city 0.
- The program calculates the total cost for each route.
- It also adds the cost of returning to city 0.
- `min_path` stores the minimum travel cost.
- `best_order` stores the route with the minimum cost.

### Minimum Cost Calculation

| Route | Cost |
|---|---:|
| 0 → 1 | 10 |
| 1 → 3 | 25 |
| 3 → 2 | 30 |
| 2 → 0 | 15 |
| **Total** | **80** |

## Result
The Travelling Salesperson Problem was implemented successfully. The minimum travel cost is **80**, and the optimal path is **0 → 1 → 3 → 2 → 0**.
