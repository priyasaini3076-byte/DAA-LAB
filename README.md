# Mody University of Science and Technology

### <img width="154" height="157" alt="image" src="https://github.com/user-attachments/assets/0660e064-d190-4e87-b097-ea3a4b961cf9" />
         

# DAA LAB RECORD

<br>

## Student Name: PRIYA

## Enrollment Number: 240081

## Faculty Name: Dr. P. K. Bishnoi

<br>

### Mody University of Science and Technology
### School of Engineering and Technology
### Lakshmangarh, Rajasthan

---

# INDEX

| S. No. | Program | Link |
|:---:|---|:---:|
| 1 | Finding Execution time | [Click Here](#program-1) |
| 2 | Finding memory used | [Click Here](#program-2) |
| 3 | Creating graph | [Click Here](#program-3) |
| 4 | Multiple graph | [Click Here](#program-4) |
| 5 | Illustrate Undirected graph | [Click Here](#program-5) |
| 6 | Illustrate directed graph | [Click Here](#program-6) |
| 7 | Illustrate undirected weighted graph | [Click Here](#program-7) |
| 8 | Illustrate directed weighted graph | [Click Here](#program-8) |
| 9 | Implementing BFS | [Click Here](#program-9) |
| 10 | Implementing DFS | [Click Here](#program-10) |
| 11 | Implementing Dijkstra function | [Click Here](#program-11) |
| 12 | Implementing Bell-Man-Ford | [Click Here](#program-12) |
| 13 | Dynamic Programming | [Click Here](#program-13) |
| 14 | Recursion | [Click Here](#program-14) |
| 15 | Addition of Two Numbers | [Click Here](#program-15) |
| 16 | Largest of Three Numbers | [Click Here](#program-16) |
| 17 | Factorial of a Number | [Click Here](#program-17) |
| 18 | Prime Number Check | [Click Here](#program-18) |
| 19 | Fibonacci Series | [Click Here](#program-19) |
| 20 | Bubble Sort | [Click Here](#program-20) |
| 21 | Selection Sort | [Click Here](#program-21) |
| 22 | Insertion Sort | [Click Here](#program-22) |
| 23 | Merge Sort | [Click Here](#program-23) |
| 24 | Quick Sort | [Click Here](#program-24) |
| 25 | Linear Search | [Click Here](#program-25) |
| 26 | Binary Search | [Click Here](#program-26) |
| 27 | Kruskal's Algorithm | [Click Here](#program-27) |
| 28 | Addition of Two Numbers | [Click Here](#program-28) |
| 29 | Prim's Algorithm | [Click Here](#program-29) |
| 30 | Fractional Knapsack Using Greedy Algorithm | [Click Here](#program-30) |





## Program 1: Finding execution time

**Aim** To write a Python program to find the excution time Program

```python
import time

start = time.time()

for i in range(1000000):
    pass

end = time.time()

print("Execution Time:", end - start, "seconds")
```

###  Output

 <img width="383" height="37" alt="image" src="https://github.com/user-attachments/assets/54ecbd99-54db-4b2b-a47c-fbb72e585696" />


[Back to Index](#index)



## Program 2: Finding memory used

**Aim:** To write a Python program to find the memory used.

**Program:**

```python
import tracemalloc

tracemalloc.start()

# Program
a = [i for i in range(100000)]

current, peak = tracemalloc.get_traced_memory()

print("Current Memory:", current, "bytes")
print("Peak Memory:", peak, "bytes")

tracemalloc.stop()
```

###  Output

  

**Sample Output Image:** <img width="267" height="54" alt="image" src="https://github.com/user-attachments/assets/8449eb4d-1c22-4058-b20b-33109c24de4e" />


[Back to Index](#index)

---

## Program 3: Creating graph

**Aim:** To write a Python program to create a graph.

**Program:**

```python
# Simple Line Graph using Text

x = [1, 2, 3, 4, 5]
y = [10, 20, 15, 30, 25]

print("Simple Line Graph")
print("X-axis:", x)
print("Y-axis:", y)
print()

for i in range(len(x)):
    print("X =", x[i], "Y =", y[i])
```



**Sample Output Image:** <img width="264" height="223" alt="image" src="https://github.com/user-attachments/assets/a1601eed-21a7-4c02-8090-b1405df9bebf" />



[Back to Index](#index)

---

## Program 4: Multiple graph

**Aim:** To write a Python program to create multiple graphs.

**Program:**

```python
import math

x = [1, 2, 3, 4, 5]

y1 = [math.log(i) for i in x]
y2 = [i for i in x]
y3 = [i * math.log(i) for i in x]
y4 = [i * i for i in x]

print("Line Graph Data")
print("X\tlog(x)\tx\txlog(x)\tx^2")

for i in range(len(x)):
    print(x[i], "\t", round(y1[i], 2), "\t",
          y2[i], "\t", round(y3[i], 2), "\t", y4[i])


 *output* <img width="264" height="182" alt="image" src="https://github.com/user-attachments/assets/8b85b2b3-4bf1-45dd-8eec-5e1f1e3a7fe0" />



[Back to Index](#index)

---

## Program 5: Illustrate Undirected graph

**Aim:** To write a Python program to illustrate an undirected graph.

**Program:**

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()


graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B)
graph.add_edge(A, C)
graph.add_edge(B, D)
graph.add_edge(C, D)

graph.print_graph()
```

### Sample Output


**Sample Output Image:** <img width="95" height="125" alt="image" src="https://github.com/user-attachments/assets/7f4861e6-9cdb-4f17-a209-9b0ca1f03a14" />



[Back to Index](#index)

---

## Program 6: Illustrate directed graph

**Aim:** To write a Python program to illustrate a directed graph.

**Program:**

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()


graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B)
graph.add_edge(A, C)
graph.add_edge(B, D)
graph.add_edge(C, D)

graph.print_graph()
```

### Sample Output



**Sample Output Image:** <img width="93" height="112" alt="image" src="https://github.com/user-attachments/assets/d2072a9a-7f08-49db-90fc-3e2f6fccb1cf" />



[Back to Index](#index)


## Program 7: Illustrate undirected weighted graph

**Aim:** To write a Python program to illustrate an undirected weighted graph.

**Program:**

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        node2.neighbors.append((node1, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"{neighbor.data}({weight})", end=" ")
            print()


graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B, 5)
graph.add_edge(A, C, 3)
graph.add_edge(B, D, 2)
graph.add_edge(C, D, 4)

graph.print_graph()
```

### Sample Output

**Sample Output Image:** <img width="162" height="129" alt="image" src="https://github.com/user-attachments/assets/27df46ac-14a1-41cd-96ee-afbc6d938c0c" />


[Back to Index](#index)

---

## Program 8: Illustrate directed weighted graph

**Aim:** To write a Python program to illustrate a directed weighted graph.

**Program:**

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"{neighbor.data}({weight})", end=" ")
            print()


graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B, 5)
graph.add_edge(A, C, 3)
graph.add_edge(B, D, 2)
graph.add_edge(C, D, 4)

graph.print_graph()
```

### Sample Output

**Sample Output Image:** <img width="141" height="109" alt="image" src="https://github.com/user-attachments/assets/6a7d9cc4-f474-4f8f-b2eb-2819edb3441c" />



[Back to Index](#index)

---

## Program 9: Implementing BFS

**Aim:** To write a Python program to implement BFS.

**Program:**

```python
from collections import deque

class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []

class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    def BFS(self, start):
        visited = set()
        queue = deque([start])
        visited.add(start)

        while queue:
            node = queue.popleft()
            print(node.data, end=" ")

            for neighbor in node.neighbors:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)

# Create graph
graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")
E = graph.add_node("E")

# Add edges
graph.add_edge(A, B)
graph.add_edge(A, C)
graph.add_edge(B, D)
graph.add_edge(C, E)

# Run BFS
print("BFS Traversal:")
graph.BFS(A)
```

### Sample Output

```text
BFS Traversal:
A B C D E
```

**Sample Output Image:** <img width="152" height="76" alt="image" src="https://github.com/user-attachments/assets/9f53450c-05d6-4eb4-8af5-92150355fc1b" />



[Back to Index](#index)

---

## Program 10: Implementing DFS

**Aim:** To write a Python program to implement DFS.

**Program:**

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    # DFS Traversal
    def DFS(self, start, visited=None):
        if visited is None:
            visited = set()

        visited.add(start)
        print(start.data, end=" ")

        for neighbor in start.neighbors:
            if neighbor not in visited:
                self.DFS(neighbor, visited)


# Create graph
graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")
E = graph.add_node("E")

# Add edges
graph.add_edge(A, B)
graph.add_edge(A, C)
graph.add_edge(B, D)
graph.add_edge(C, E)

# Run DFS
print("DFS Traversal:")
graph.DFS(A)
print()
```

### Sample Output

**Sample Output Image:** <img width="171" height="80" alt="image" src="https://github.com/user-attachments/assets/1e2f21e7-762d-4b3d-a8dd-f554835de892" />



[Back to Index](#index)

---

## Program 11: Implementing Dijkstra function

**Aim:** To write a Python program to implement Dijkstra function.

**Program:**

```python
import heapq

class Graph:
    def __init__(self):
        self.nodes = set()
        self.neighbors = {}

    def add_node(self, node):
        self.nodes.add(node)
        self.neighbors[node] = {}
        return node

    def add_edge(self, node1, node2, weight):
        self.neighbors[node1][node2] = weight

    def dijkstra(self, source):
        distance = {node: float('inf') for node in self.nodes}
        distance[source] = 0

        priority_queue = [(0, source)]

        while priority_queue:
            current_dist, current = heapq.heappop(priority_queue)

            if current_dist > distance[current]:
                continue

            for neighbor, weight in self.neighbors[current].items():
                new_distance = current_dist + weight

                if new_distance < distance[neighbor]:
                    distance[neighbor] = new_distance
                    heapq.heappush(
                        priority_queue,
                        (new_distance, neighbor)
                    )

        return distance


# Graph Creation
g = Graph()

A = g.add_node("A")
B = g.add_node("B")
C = g.add_node("C")
D = g.add_node("D")

g.add_edge(A, B, 4)
g.add_edge(A, C, 2)
g.add_edge(C, B, 1)
g.add_edge(B, D, 3)
g.add_edge(C, D, 5)

# Call Dijkstra and Print Distances
distance = g.dijkstra(A)

print("Shortest distances from A:")
for node, dist in distance.items():
    print(node, "=", dist)
```

### Sample Output

**Sample Output Image:**<img width="245" height="135" alt="image" src="https://github.com/user-attachments/assets/18b7d67e-d4e5-49b8-b982-b47007bfc0b9" />



[Back to Index](#index)

---

## Program 12: Implementing Bell-Man-Ford

**Aim:** To write a Python program to implement Bell-Man-Ford.

**Program:**

```python
class Graph:
    def __init__(self):
        self.nodes = set()
        self.edges = []

    def add_node(self, node):
        self.nodes.add(node)
        return node

    def add_edge(self, node1, node2, weight):
        self.edges.append((node1, node2, weight))

    def print_graph(self):
        print("Graph Edges:")
        for u, v, weight in self.edges:
            print(u, "->", v, "=", weight)

    def bellman_ford(self, source):
        distance = {
            node: float('inf') for node in self.nodes
        }
        distance[source] = 0

        # Relax all edges |V| - 1 times
        for _ in range(len(self.nodes) - 1):
            updated = False

            for u, v, weight in self.edges:
                if distance[u] != float('inf'):
                    new_distance = distance[u] + weight

                    if new_distance < distance[v]:
                        distance[v] = new_distance
                        updated = True

            if not updated:
                break

        # Check for a negative-weight cycle
        for u, v, weight in self.edges:
            if (distance[u] != float('inf')
                    and distance[u] + weight < distance[v]):
                print("Negative weight cycle detected!")
                return None

        return distance


# Graph Creation
g = Graph()

A = g.add_node("A")
B = g.add_node("B")
C = g.add_node("C")
D = g.add_node("D")

g.add_edge(A, B, 4)
g.add_edge(A, C, 2)
g.add_edge(B, C, -3)
g.add_edge(C, D, 5)
g.add_edge(B, D, 4)

# Print Graph
g.print_graph()

# Call Bellman-Ford and Print Distances
distance = g.bellman_ford(A)

if distance is not None:
    print("\nShortest distances from A:")
    for node, dist in distance.items():
        print(node, "=", dist)
```

### Sample Output<img width="253" height="290" alt="image" src="https://github.com/user-attachments/assets/0c0ac886-dbec-4b81-85a7-07a0a9053b8c" />

**Sample Output Image:** 


[Back to Index](#index)


## Program 13: Dynamic Programming

### Aim
To write a Python program to implement Fibonacci series using Dynamic Programming.

### Program

```python
def fib(n):
    dp = [0] * (n + 1)
    dp[1] = 1

    for i in range(2, n + 1):
        dp[i] = dp[i-1] + dp[i-2]

    return dp[n]

print(fib(5))

### Output<img width="280" height="226" alt="image" src="https://github.com/user-attachments/assets/cfc56c02-0f3f-462c-8ec4-727603195f4d" />




[Back to Index](#index)

---

## Program 14: Recursion

### Aim
To write a Python program to implement Fibonacci series using Recursion.

### Program

```python
def fib(n):
    if n <= 1:
        return n
    return fib(n-1) + fib(n-2)

print(fib(5))
```

### Sample Output

### Output Image<img width="235" height="186" alt="image" src="https://github.com/user-attachments/assets/6af4d1c7-a1ac-4558-b304-175bfccaa2e0" />




[Back to Index](#index)

---

## Program 15: Addition of Two Numbers

### Aim
To write a Python program to find the addition of two numbers.

### Program

```python
a = 10
b = 20

sum = a + b

print("Sum =", sum)
```

### Sample Output

### Output Image
![Program 15 Output]<img width="367" height="123" alt="image" src="https://github.com/user-attachments/assets/9f4cef40-8a61-4a05-a2f5-c338fb405c93" />



[Back to Index](#index)

---

## Program 16: Largest of Three Numbers

### Aim
To write a Python program to find the largest of three numbers.

### Program

```python
a = 10
b = 25
c = 15

if a >= b and a >= c:
    print("Largest =", a)
elif b >= a and b >= c:
    print("Largest =", b)
else:
    print("Largest =", c)
```

### Sample Output

### Output Image
![Program 16 Output]<img width="354" height="165" alt="image" src="https://github.com/user-attachments/assets/eb01f9f8-5493-4302-b049-78ae45ee2d37" />



[Back to Index](#index)

---

## Program 17: Factorial of a Number

### Aim
To write a Python program to find the factorial of a number.

### Program

```python
n = 5
fact = 1

for i in range(1, n + 1):
    fact = fact * i

print("Factorial =", fact)
```

### Sample Output

### Output Image
![Program 17 Output]<img width="282" height="100" alt="image" src="https://github.com/user-attachments/assets/49ea69eb-328d-4d76-91dc-0ca25fe9e3a2" />



[Back to Index](#index)

---

## Program 18: Prime Number Check

### Aim
To write a Python program to check whether a number is prime or not.

### Program

```python
n = 7

if n > 1:
    for i in range(2, n):
        if n % i == 0:
            print("Not a Prime Number")
            break
    else:
        print("Prime Number")
else:
    print("Not a Prime Number")
```

### Sample Output
### Output Image
![Program 18 Output]<img width="288" height="114" alt="image" src="https://github.com/user-attachments/assets/d57c9569-6e1b-4d44-b67f-e755882abf1c" />



[Back to Index](#index)

---

## Program 19: Fibonacci Series

### Aim
To write a Python program to print the Fibonacci series.

### Program

```python
n = 7

a = 0
b = 1

for i in range(n):
    print(a, end=" ")
    a, b = b, a + b
```

### Sample Output

### Output Image
![Program 19 Output]<img width="379" height="102" alt="image" src="https://github.com/user-attachments/assets/f46ec61a-d225-4fee-a0df-bbc06abf7277" />


[Back to Index](#index)

---

## Program 20: Bubble Sort

### Aim
To write a Python program to sort elements using Bubble Sort.

### Program

```python
arr = [5, 2, 8, 1, 3]

n = len(arr)

for i in range(n):
    for j in range(0, n-i-1):
        if arr[j] > arr[j+1]:
            arr[j], arr[j+1] = arr[j+1], arr[j]

print("Sorted Array:", arr)
```

### Output Image
 <img width="639" height="111" alt="image" src="https://github.com/user-attachments/assets/a155507c-93f0-4a89-8dcf-b7f196f3f99b" />



[Back to Index](#index)

---

## Program 21: Selection Sort

### Aim
To write a Python program to sort elements using Selection Sort.

### Program

```python
arr = [64, 25, 12, 22, 11]

n = len(arr)

for i in range(n):
    min_index = i

    for j in range(i+1, n):
        if arr[j] < arr[min_index]:
            min_index = j

    arr[i], arr[min_index] = arr[min_index], arr[i]

print("Sorted Array:", arr)
```

### Sample Output

```text
Sorted Array: [11, 12, 22, 25, 64]
```

### Output Image
![Program 21 Output]<img width="507" height="58" alt="image" src="https://github.com/user-attachments/assets/b396d706-08df-47de-b901-693d07430c46" />


[Back to Index](#index)

---

## Program 22: Insertion Sort

### Aim
To write a Python program to sort elements using Insertion Sort.

### Program

```python
arr = [12, 11, 13, 5, 6]

for i in range(1, len(arr)):
    key = arr[i]
    j = i - 1

    while j >= 0 and key < arr[j]:
        arr[j + 1] = arr[j]
        j -= 1

    arr[j + 1] = key

print("Sorted Array:", arr)
```

### Sample Output

```text
Sorted Array: [5, 6, 11, 12, 13]
```

### Output Image
![Program 22 Output]<img width="451" height="54" alt="image" src="https://github.com/user-attachments/assets/249f94b0-6e94-47ef-9ef0-d062eb558049" />


[Back to Index](#index)

---

## Program 23: Merge Sort

### Aim
To write a Python program to sort elements using Merge Sort.

### Program

```python
def merge_sort(arr):
    if len(arr) > 1:
        mid = len(arr) // 2

        left = arr[:mid]
        right = arr[mid:]

        merge_sort(left)
        merge_sort(right)

        i = j = k = 0

        while i < len(left) and j < len(right):
            if left[i] < right[j]:
                arr[k] = left[i]
                i += 1
            else:
                arr[k] = right[j]
                j += 1
            k += 1

        while i < len(left):
            arr[k] = left[i]
            i += 1
            k += 1

        while j < len(right):
            arr[k] = right[j]
            j += 1
            k += 1

arr = [38, 27, 43, 3, 9, 82, 10]

merge_sort(arr)

print("Sorted Array:", arr)
```

### Sample Output

```text
Sorted Array: [3, 9, 10, 27, 38, 43, 82]
```

### Output Image
![Program 23 Output]<img width="469" height="55" alt="image" src="https://github.com/user-attachments/assets/fd023124-5881-4608-81a8-6187b5261c28" />


[Back to Index](#index)

---

## Program 24: Quick Sort

### Aim
To write a Python program to sort elements using Quick Sort.

### Program

```python
def quick_sort(arr):
    if len(arr) <= 1:
        return arr

    pivot = arr[0]

    left = [x for x in arr[1:] if x <= pivot]
    right = [x for x in arr[1:] if x > pivot]

    return quick_sort(left) + [pivot] + quick_sort(right)

arr = [10, 7, 8, 9, 1, 5]

print("Sorted Array:", quick_sort(arr))
```

### Sample Output

```text
Sorted Array: [1, 5, 7, 8, 9, 10]
```

### Output Image
![Program 24 Output]<img width="525" height="55" alt="image" src="https://github.com/user-attachments/assets/52d73c49-e1b7-41af-be85-c806d31930b6" />


[Back to Index](#index)

---

## Program 25: Linear Search

### Aim
To write a Python program to search an element using Linear Search.

### Program

```python
arr = [10, 20, 30, 40, 50]

key = 30

for i in range(len(arr)):
    if arr[i] == key:
        print("Element found at position", i + 1)
        break
else:
    print("Element not found")
```

### Sample Output

```text
Element found at position 3
```

### Output Image
![Program 25 Output]<img width="471" height="88" alt="image" src="https://github.com/user-attachments/assets/546811c8-7df0-4cc6-8ce6-8501a1f419bd" />


[Back to Index](#index)

---

## Program 26: Binary Search

### Aim
To write a Python program to search an element using Binary Search.

### Program

```python
arr = [50, 10, 40, 20, 30]

arr.sort()

key = 30

low = 0
high = len(arr) - 1

while low <= high:
    mid = (low + high) // 2

    if arr[mid] == key:
        print("Element found at position", mid + 1)
        break
    elif arr[mid] < key:
        low = mid + 1
    else:
        high = mid - 1
else:
    print("Element not found")
```

### Sample Output

```text
Element found at position 3
```

### Output Image
![Program 26 Output]<img width="463" height="73" alt="image" src="https://github.com/user-attachments/assets/673e4879-b554-45fe-ace1-f1175117a789" />


[Back to Index](#index)

---

## Program 27: Kruskal's Algorithm

### Aim
To write a Python program to implement Kruskal's Algorithm to find the Minimum Spanning Tree (MST).

### Program

```python
vertices = ['A', 'B', 'C', 'D', 'E']

edges = [
    ('A', 'B', 2),
    ('A', 'C', 3),
    ('B', 'C', 1),
    ('B', 'D', 4),
    ('C', 'D', 5),
    ('C', 'E', 6),
    ('D', 'E', 2)
]

parent = {v: v for v in vertices}

def find(v):
    if parent[v] != v:
        parent[v] = find(parent[v])
    return parent[v]

mst = []
edges.sort(key=lambda x: x[2])

for u, v, w in edges:
    root_u = find(u)
    root_v = find(v)

    if root_u != root_v:
        mst.append((u, v, w))
        parent[root_u] = root_v

print("Minimum Spanning Tree:")
total = 0

for u, v, w in mst:
    print(u, "-", v, ":", w)
    total += w

print("Total Weight:", total)
```

### Sample Output

```text
Minimum Spanning Tree:
B - C : 1
A - B : 2
D - E : 2
B - D : 4
Total Weight: 9
```

### Output Image
![Program 27 Output]<img width="169" height="150" alt="image" src="https://github.com/user-attachments/assets/e664595c-de90-45bd-8bf7-12a8ecb4a919" />


[Back to Index](#index)

---

## Program 28: Prim's Algorithm

### Aim
To write a Python program to implement Prim's Algorithm to find the Minimum Spanning Tree (MST).

### Program

```python
import heapq

graph = {
    'A': [('B', 2), ('C', 3)],
    'B': [('A', 2), ('C', 1), ('D', 4)],
    'C': [('A', 3), ('B', 1), ('D', 5), ('E', 6)],
    'D': [('B', 4), ('C', 5), ('E', 2)],
    'E': [('C', 6), ('D', 2)]
}

visited = set()
mst = []
min_heap = [(0, 'A', None)]

while min_heap:
    weight, node, parent = heapq.heappop(min_heap)

    if node in visited:
        continue

    visited.add(node)

    if parent is not None:
        mst.append((parent, node, weight))

    for neighbor, w in graph[node]:
        if neighbor not in visited:
            heapq.heappush(min_heap, (w, neighbor, node))

print("Minimum Spanning Tree:")
total = 0

for u, v, w in mst:
    print(u, "-", v, ":", w)
    total += w

print("Total Weight:", total)
```

### Sample Output

```text
Minimum Spanning Tree:
A - B : 2
B - C : 1
B - D : 4
D - E : 2
Total Weight: 9
```

### Output Image
![Program 28 Output]<img width="160" height="162" alt="image" src="https://github.com/user-attachments/assets/d89f453f-62b9-4435-b6f5-714ce5330813" />


[Back to Index](#index)

---

## Program 29: Fractional Knapsack Using Greedy Algorithm

### Aim
To write a Python program to implement Fractional Knapsack using the Greedy Algorithm.

### Program

```python
def fractional_knapsack(items, capacity):
    items.sort(key=lambda x: x[1] / x[0], reverse=True)

    total_value = 0

    for weight, value in items:
        if capacity >= weight:
            capacity -= weight
            total_value += value
        else:
            total_value += value * (capacity / weight)
            break

    return total_value

items = [(10, 60), (20, 100), (30, 120)]
capacity = 50

print("Maximum Value:", fractional_knapsack(items, capacity))
```

### Sample Output

 <img width="294" height="220" alt="image" src="https://github.com/user-attachments/assets/ae9816f3-33f9-48a7-907f-c3d2d7adf28b" />


### Output Image
![Program 29 Output](Program29.png)

[Back to Index](#index)


