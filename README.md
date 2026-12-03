# Experiment 2: Min Heap and Max Heap Using Arrays

## Aim
To construct Min Heap and Max Heap using arrays, delete any element and display the contents of the heaps.

## Python Program

```python
import heapq

min_heap = []
max_heap = []

elements = [40, 10, 30, 50, 20]

print("Inserting elements:", elements)

for e in elements:
    heapq.heappush(min_heap, e)
    heapq.heappush(max_heap, -e)

print("Min Heap:", min_heap)
print("Max Heap:", [-x for x in max_heap])

val = 30

print("\nDeleting", val, "...")

if val in min_heap:
    min_heap.remove(val)
    heapq.heapify(min_heap)

if -val in max_heap:
    max_heap.remove(-val)
    heapq.heapify(max_heap)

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
