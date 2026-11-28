### Mody University of Science and Technology
### School of Engineering and Technology
### Lakshmangarh, Rajasthan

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

### Sample Output

![Output](images/program1.png)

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

### Sample Output

```text
Current Memory: 3992704 bytes
Peak Memory: 3992904 bytes
```

**Sample Output Image:** Add your screenshot here.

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

### Sample Output

```text
Simple Line Graph
X-axis: [1, 2, 3, 4, 5]
Y-axis: [10, 20, 15, 30, 25]

X = 1 Y = 10
X = 2 Y = 20
X = 3 Y = 15
X = 4 Y = 30
X = 5 Y = 25
```

**Sample Output Image:** WhatsApp Image 2026-10-26 at 4 36 19 PM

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
```

### Sample Output

```text
Line Graph Data
X	log(x)	x	xlog(x)	x^2
1 	0.0 	1 	0.0 	1
2 	0.69 	2 	1.39 	4
3 	1.1 	3 	3.3 	9
4 	1.39 	4 	5.55 	16
5 	1.61 	5 	8.05 	25
```

**Sample Output Image:** WhatsApp Image 2026-10-26 at 4 39 16 PM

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

```text
A -> B C
B -> A D
C -> A D
D -> B C
```

**Sample Output Image:** WhatsApp Image 2026-10-26 at 4 41 51 PM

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

```text
A -> B C
B -> D
C -> D
D ->
```

**Sample Output Image:** WhatsApp Image 2026-10-26 at 4 43 11 PM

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

```text
A -> B(5) C(3)
B -> A(5) D(2)
C -> A(3) D(4)
D -> B(2) C(4)
```

**Sample Output Image:** WhatsApp Image 2026-10-26 at 4 44 32 PM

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

```text
A -> B(5) C(3)
B -> D(2)
C -> D(4)
D ->
```

**Sample Output Image:** WhatsApp Image 2026-10-26 at 4 45 11 PM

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

**Sample Output Image:** WhatsApp Image 2026-10-26 at 4 48 22 PM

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

```text
DFS Traversal:
A B D C E
```

**Sample Output Image:** WhatsApp Image 2026-10-26 at 4 49 30 PM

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

```text
Shortest distances from A:
A = 0
B = 3
C = 2
D = 6
```

**Sample Output Image:** WhatsApp Image 2026-10-26 at 4 52 42 PM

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

### Sample Output

```text
Graph Edges:
A -> B = 4
A -> C = 2
B -> C = -3
C -> D = 5
B -> D = 4

Shortest distances from A:
A = 0
B = 4
C = 1
D = 6
```

**Sample Output Image:** WhatsApp Image 2026-10-26 at 4 53 27 PM

[Back to Index](#index)


