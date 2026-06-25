# 🌐 Graph DSA — Complete Reference Guide

> **Repository:** `graph-dsa-complete`
> **Author:** Yaswanth | GitHub: [@yaswanth-004](https://github.com/yaswanth-004)
> **Part of:** 30 Days DSA Challenge — Day 30

---

## 📚 Table of Contents

1. [What is a Graph?](#1-what-is-a-graph)
2. [Types of Graphs](#2-types-of-graphs)
3. [Graph Representations](#3-graph-representations)
4. [BFS — Breadth First Search](#4-bfs--breadth-first-search)
5. [DFS — Depth First Search](#5-dfs--depth-first-search)
6. [Cycle Detection](#6-cycle-detection)
7. [Connected Components](#7-connected-components)
8. [Topological Sort](#8-topological-sort)
9. [Shortest Path — Dijkstra's Algorithm](#9-shortest-path--dijkstras-algorithm)
10. [Loop / Cycle Problems](#10-loop--cycle-problems)
11. [Interview Problems](#11-interview-problems)
12. [Complexity Cheat Sheet](#12-complexity-cheat-sheet)

---

## 1. What is a Graph?

A **Graph** is a non-linear data structure consisting of:
- **Vertices (Nodes)** — the entities
- **Edges** — connections between entities

Unlike trees, graphs:
- Can have **cycles**
- Can be **disconnected**
- Nodes can have **multiple parents**

### Real World Examples
| Use Case | Graph Type |
|----------|-----------|
| Google Maps | Weighted Directed Graph |
| Facebook Friends | Undirected Graph |
| Instagram Follow | Directed Graph |
| Package Dependencies | DAG (Directed Acyclic Graph) |
| Web Crawling | Directed Graph |

---

## 2. Types of Graphs

### 2.1 Based on Direction
```
Undirected Graph:        Directed Graph (Digraph):
  A --- B                  A ---> B
  |     |                  |
  C --- D                  v
                           C ---> D
```

### 2.2 Based on Weight
```
Unweighted:    Weighted:
A --- B         A --5-- B
                |       |
               3|      2|
                C --7-- D
```

### 2.3 Special Types

| Type | Description |
|------|-------------|
| **Simple Graph** | No self-loops, no multiple edges |
| **Multigraph** | Multiple edges between same nodes |
| **Complete Graph** | Every node connected to every other |
| **DAG** | Directed Acyclic Graph — no cycles |
| **Bipartite Graph** | Nodes split into 2 groups, edges only between groups |
| **Tree** | Connected undirected graph with no cycles |

---

## 3. Graph Representations

### 3.1 Adjacency Matrix

```python
# Graph with 4 nodes: 0, 1, 2, 3
# Edge: 0->1, 0->2, 1->3, 2->3

adj_matrix = [
    [0, 1, 1, 0],   # node 0
    [0, 0, 0, 1],   # node 1
    [0, 0, 0, 1],   # node 2
    [0, 0, 0, 0],   # node 3
]

# Check if edge exists: O(1)
# Space: O(V²) — not good for sparse graphs
```

```java
int[][] adjMatrix = new int[4][4];
adjMatrix[0][1] = 1;
adjMatrix[0][2] = 1;
adjMatrix[1][3] = 1;
adjMatrix[2][3] = 1;
```

### 3.2 Adjacency List ✅ (Preferred)

```python
from collections import defaultdict

class Graph:
    def __init__(self):
        self.graph = defaultdict(list)

    def add_edge(self, u, v):
        self.graph[u].append(v)
        # For undirected: self.graph[v].append(u)

g = Graph()
g.add_edge(0, 1)
g.add_edge(0, 2)
g.add_edge(1, 3)
g.add_edge(2, 3)

# g.graph = {0: [1, 2], 1: [3], 2: [3]}
# Space: O(V + E) — efficient for sparse graphs
```

```java
import java.util.*;

Map<Integer, List<Integer>> graph = new HashMap<>();
graph.put(0, Arrays.asList(1, 2));
graph.put(1, Arrays.asList(3));
graph.put(2, Arrays.asList(3));
```

### When to Use Which?
| Criteria | Adjacency Matrix | Adjacency List |
|----------|-----------------|----------------|
| Space | O(V²) | O(V + E) |
| Check edge (u,v) | O(1) | O(degree) |
| Get all neighbors | O(V) | O(degree) |
| Best for | Dense graphs | Sparse graphs |

---

## 4. BFS — Breadth First Search

BFS explores level by level using a **Queue**.

### How It Works
```
Graph:  0 → 1 → 3
        ↓
        2 → 3

BFS from 0: [0, 1, 2, 3]
Level 0: [0]
Level 1: [1, 2]
Level 2: [3]
```

### Python Implementation

```python
from collections import deque

def bfs(graph, start):
    visited = set()
    queue = deque([start])
    visited.add(start)
    result = []

    while queue:
        node = queue.popleft()
        result.append(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return result

# Example
graph = {0: [1, 2], 1: [3], 2: [3], 3: []}
print(bfs(graph, 0))  # [0, 1, 2, 3]
```

### Java Implementation

```java
import java.util.*;

public static List<Integer> bfs(Map<Integer, List<Integer>> graph, int start) {
    List<Integer> result = new ArrayList<>();
    Set<Integer> visited = new HashSet<>();
    Queue<Integer> queue = new LinkedList<>();

    queue.add(start);
    visited.add(start);

    while (!queue.isEmpty()) {
        int node = queue.poll();
        result.add(node);

        for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            if (!visited.contains(neighbor)) {
                visited.add(neighbor);
                queue.add(neighbor);
            }
        }
    }
    return result;
}
```

### BFS Use Cases
- Shortest path in **unweighted** graph
- Level order traversal
- Find all nodes at distance K
- Check if graph is bipartite

**Time:** O(V + E) | **Space:** O(V)

---

## 5. DFS — Depth First Search

DFS explores as deep as possible using a **Stack** (or recursion).

### How It Works
```
Graph:  0 → 1 → 3
        ↓
        2 → 3

DFS from 0: [0, 1, 3, 2]  (one possible order)
Goes deep before backtracking
```

### Python — Recursive

```python
def dfs_recursive(graph, node, visited=None, result=None):
    if visited is None:
        visited = set()
        result = []

    visited.add(node)
    result.append(node)

    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs_recursive(graph, neighbor, visited, result)

    return result

graph = {0: [1, 2], 1: [3], 2: [3], 3: []}
print(dfs_recursive(graph, 0))  # [0, 1, 3, 2]
```

### Python — Iterative

```python
def dfs_iterative(graph, start):
    visited = set()
    stack = [start]
    result = []

    while stack:
        node = stack.pop()
        if node not in visited:
            visited.add(node)
            result.append(node)
            for neighbor in reversed(graph[node]):
                if neighbor not in visited:
                    stack.append(neighbor)

    return result
```

### Java Implementation

```java
public static List<Integer> dfs(Map<Integer, List<Integer>> graph, int start) {
    List<Integer> result = new ArrayList<>();
    Set<Integer> visited = new HashSet<>();
    Stack<Integer> stack = new Stack<>();

    stack.push(start);

    while (!stack.isEmpty()) {
        int node = stack.pop();
        if (!visited.contains(node)) {
            visited.add(node);
            result.add(node);
            List<Integer> neighbors = graph.getOrDefault(node, new ArrayList<>());
            for (int i = neighbors.size() - 1; i >= 0; i--) {
                if (!visited.contains(neighbors.get(i))) {
                    stack.push(neighbors.get(i));
                }
            }
        }
    }
    return result;
}
```

### DFS Use Cases
- Detect cycles
- Topological sort
- Find connected components
- Solve maze / path problems
- Find strongly connected components

**Time:** O(V + E) | **Space:** O(V)

---

## 6. Cycle Detection

### 6.1 Undirected Graph — Using DFS

```python
def has_cycle_undirected(graph, n):
    visited = set()

    def dfs(node, parent):
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                if dfs(neighbor, node):
                    return True
            elif neighbor != parent:
                return True  # Back edge found = cycle
        return False

    for node in range(n):
        if node not in visited:
            if dfs(node, -1):
                return True
    return False
```

### 6.2 Directed Graph — Using DFS + Recursion Stack

```python
def has_cycle_directed(graph, n):
    visited = set()
    rec_stack = set()  # nodes in current DFS path

    def dfs(node):
        visited.add(node)
        rec_stack.add(node)

        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                if dfs(neighbor):
                    return True
            elif neighbor in rec_stack:
                return True  # Back edge in directed graph = cycle

        rec_stack.remove(node)
        return False

    for node in range(n):
        if node not in visited:
            if dfs(node):
                return True
    return False
```

### 6.3 Using BFS — Kahn's Algorithm (for directed)

```python
from collections import deque

def has_cycle_kahn(graph, n):
    in_degree = [0] * n
    for node in graph:
        for neighbor in graph[node]:
            in_degree[neighbor] += 1

    queue = deque([i for i in range(n) if in_degree[i] == 0])
    count = 0

    while queue:
        node = queue.popleft()
        count += 1
        for neighbor in graph.get(node, []):
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return count != n  # If not all nodes processed, cycle exists
```

---

## 7. Connected Components

### 7.1 Undirected Graph

```python
def count_components(graph, n):
    visited = set()
    count = 0

    def dfs(node):
        visited.add(node)
        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                dfs(neighbor)

    for node in range(n):
        if node not in visited:
            dfs(node)
            count += 1

    return count

# Example: nodes 0,1,2 connected; nodes 3,4 connected
graph = {0:[1,2], 1:[0,2], 2:[0,1], 3:[4], 4:[3]}
print(count_components(graph, 5))  # 2
```

### 7.2 Union-Find (Disjoint Set Union)

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # path compression
        return self.parent[x]

    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px == py:
            return False  # already connected = cycle!
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
        return True

# Use for: cycle detection, Kruskal's MST, number of islands
```

---

## 8. Topological Sort

Only valid for **DAG (Directed Acyclic Graph)**.
Order nodes such that for every edge u→v, u comes before v.

### Use Cases
- Build systems (compile order)
- Course prerequisites
- Package installation order
- Task scheduling

### 8.1 DFS Based (Post-order)

```python
def topological_sort_dfs(graph, n):
    visited = set()
    stack = []

    def dfs(node):
        visited.add(node)
        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                dfs(neighbor)
        stack.append(node)  # add after visiting all neighbors

    for node in range(n):
        if node not in visited:
            dfs(node)

    return stack[::-1]  # reverse

# Example: 5→2→3, 5→0, 4→0, 4→1, 2→3
graph = {5:[2,0], 4:[0,1], 2:[3], 3:[], 1:[], 0:[]}
print(topological_sort_dfs(graph, 6))  # [5, 4, 2, 3, 1, 0]
```

### 8.2 BFS Based — Kahn's Algorithm ✅

```python
from collections import deque

def topological_sort_kahn(graph, n):
    in_degree = [0] * n
    for node in graph:
        for neighbor in graph[node]:
            in_degree[neighbor] += 1

    queue = deque([i for i in range(n) if in_degree[i] == 0])
    result = []

    while queue:
        node = queue.popleft()
        result.append(node)
        for neighbor in graph.get(node, []):
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return result if len(result) == n else []  # empty if cycle
```

---

## 9. Shortest Path — Dijkstra's Algorithm

For **weighted graphs** with non-negative weights.

```python
import heapq

def dijkstra(graph, start, n):
    # graph[u] = [(weight, v), ...]
    dist = [float('inf')] * n
    dist[start] = 0
    min_heap = [(0, start)]  # (distance, node)

    while min_heap:
        d, node = heapq.heappop(min_heap)

        if d > dist[node]:
            continue  # outdated entry

        for weight, neighbor in graph.get(node, []):
            new_dist = dist[node] + weight
            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                heapq.heappush(min_heap, (new_dist, neighbor))

    return dist

# Example
graph = {
    0: [(4, 1), (1, 2)],
    1: [(1, 3)],
    2: [(2, 1), (5, 3)],
    3: []
}
print(dijkstra(graph, 0, 4))  # [0, 3, 1, 4]
```

**Time:** O((V + E) log V) | **Space:** O(V)

---

## 10. Loop / Cycle Problems

### Problem 1 — Detect Cycle in Undirected Graph (LeetCode style)
```python
def can_finish(num_courses, prerequisites):
    graph = {i: [] for i in range(num_courses)}
    for a, b in prerequisites:
        graph[b].append(a)

    # 0 = unvisited, 1 = visiting, 2 = visited
    state = [0] * num_courses

    def dfs(node):
        if state[node] == 1:
            return False  # cycle
        if state[node] == 2:
            return True   # already processed

        state[node] = 1
        for neighbor in graph[node]:
            if not dfs(neighbor):
                return False
        state[node] = 2
        return True

    return all(dfs(i) for i in range(num_courses))
```

### Problem 2 — Number of Islands (Classic BFS/DFS)
```python
def num_islands(grid):
    if not grid:
        return 0

    rows, cols = len(grid), len(grid[0])
    count = 0

    def dfs(r, c):
        if r < 0 or r >= rows or c < 0 or c >= cols or grid[r][c] == '0':
            return
        grid[r][c] = '0'  # mark visited
        dfs(r+1, c); dfs(r-1, c)
        dfs(r, c+1); dfs(r, c-1)

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                dfs(r, c)
                count += 1

    return count
```

### Problem 3 — Find if Path Exists (BFS)
```python
from collections import deque

def valid_path(n, edges, source, destination):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()
    queue = deque([source])
    visited.add(source)

    while queue:
        node = queue.popleft()
        if node == destination:
            return True
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    return False
```

---

## 11. Interview Problems

| Problem | Technique | Difficulty |
|---------|-----------|------------|
| Number of Islands | DFS/BFS | Medium |
| Course Schedule | Cycle Detection (DFS) | Medium |
| Course Schedule II | Topological Sort | Medium |
| Clone Graph | BFS + HashMap | Medium |
| Word Ladder | BFS (shortest path) | Hard |
| Pacific Atlantic Water Flow | Multi-source DFS | Medium |
| Alien Dictionary | Topological Sort | Hard |
| Network Delay Time | Dijkstra | Medium |
| Find if Path Exists | BFS/DFS | Easy |
| Rotting Oranges | Multi-source BFS | Medium |
| Surrounded Regions | DFS from boundary | Medium |
| Graph Valid Tree | Union-Find / DFS | Medium |

---

## 12. Complexity Cheat Sheet

| Algorithm | Time | Space | Best For |
|-----------|------|-------|----------|
| BFS | O(V + E) | O(V) | Shortest path (unweighted) |
| DFS | O(V + E) | O(V) | Cycle detection, components |
| Dijkstra | O((V+E) log V) | O(V) | Shortest path (weighted) |
| Bellman-Ford | O(VE) | O(V) | Negative weights |
| Topological Sort | O(V + E) | O(V) | DAG ordering |
| Union-Find | O(α(n)) ≈ O(1) | O(V) | Dynamic connectivity |

---

## 🔑 Key Patterns to Remember

```
Need shortest path?
  → Unweighted graph  : BFS
  → Weighted graph    : Dijkstra
  → Negative weights  : Bellman-Ford

Need to detect cycle?
  → Undirected        : DFS with parent tracking
  → Directed          : DFS with recursion stack OR Kahn's BFS

Need ordering of tasks?
  → Topological Sort (DFS post-order or Kahn's BFS)

Need to find groups/clusters?
  → Connected Components (DFS/BFS) or Union-Find

Graph on a grid (0/1 matrix)?
  → Treat each cell as a node, 4-directional neighbors as edges
  → BFS for shortest path, DFS for area/component
```

---

> 🌟 **Star this repo** if it helped you!
> 
> Connect with me on LinkedIn: [Yaswanth](https://www.linkedin.com/in/yaswanth-004)
> 
> Part of **#30DaysOfDSA** challenge — Day 30 🎉
