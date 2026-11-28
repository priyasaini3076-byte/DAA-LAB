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

