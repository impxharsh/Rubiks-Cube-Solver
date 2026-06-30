# Rubik's Cube Solver 🧩

A high-performance **Rubik's Cube Solver** built using **C++** that demonstrates the application of **Object-Oriented Programming, Artificial Intelligence search algorithms, heuristic optimization, and pattern databases**.

The project models a real-world Rubik's Cube as a computer-understandable structure and uses advanced search techniques to efficiently find solutions.

---

## 🚀 Project Overview

Solving a Rubik's Cube is a challenging problem because of its enormous state space:

- A standard 3×3×3 Rubik's Cube has approximately:

```
43,252,003,274,489,856,000
```

possible configurations.

A brute-force approach is practically impossible. This project solves the cube by combining:

- Efficient cube representation
- Object-Oriented design principles
- Graph search algorithms
- Heuristic search
- Pattern Databases for optimized decision making

The solver takes an initial cube configuration as input and finds a sequence of moves that transforms it into the solved state.

---

# ✨ Features

✅ Real-world Rubik's Cube modeling  
✅ Object-Oriented Cube representation  
✅ Multiple solving algorithms  
✅ Efficient state exploration  
✅ Heuristic-based searching  
✅ Pattern Database optimization  
✅ Custom hashing for cube states  
✅ File saving/loading support  
✅ Memory-efficient cube encoding using bits

---

# 🧠 Algorithms Implemented

The project explores multiple AI search techniques:

## Breadth First Search (BFS)

BFS explores states level by level and guarantees the shortest solution.

**Advantages**
- Finds optimal solutions
- Simple implementation

**Limitations**
- Requires huge memory for large search spaces

---

## Depth First Search (DFS)

DFS explores one path deeply before backtracking.

**Advantages**
- Low memory usage

**Limitations**
- Does not guarantee optimal solutions
- Can get stuck exploring unnecessary paths

---

## Iterative Deepening DFS (IDDFS)

A combination of BFS and DFS.

It repeatedly performs DFS with increasing depth limits.

**Advantages**
- Finds optimal solutions
- Uses less memory compared to BFS

---

## Iterative Deepening A* (IDA*)

The main solving algorithm used in this project.

IDA* combines:

- Depth First Search
- A* heuristic evaluation

The search decision is based on:

```
f(n) = g(n) + h(n)
```

where:

- `g(n)` = cost to reach current state
- `h(n)` = estimated cost to reach goal state

---

# 🔍 Heuristics and Pattern Databases

A major challenge in solving Rubik's Cube is estimating how close a state is to the solved state.

This project implements **Pattern Databases** to generate strong heuristics.

A Pattern Database:

1. Stores precomputed distances from selected cube patterns to the solved state.
2. Uses these distances during search.
3. Reduces the number of states explored.

This significantly improves IDA* performance.

---

# 🏗️ Object-Oriented Design

The project heavily uses Object-Oriented Programming principles.

## Cube Representation

The Rubik's Cube is modeled as a class containing:

- Cube state
- Face rotations
- Move generation
- State comparison

Example:

```
RubiksCube
      |
      ├── Rotate()
      ├── IsSolved()
      ├── GetState()
      └── Print()
```

---

## Base Classes

The project uses reusable base classes:

### Rubik's Cube Base Class

Provides common cube functionality that can be extended for different cube representations.

### Pattern Database Base Class

Provides a framework for creating different heuristic databases.

---

# 💻 OOP Concepts Used

This project demonstrates practical usage of:

## Classes and Objects

Representing real-world entities such as:

- Rubik's Cube
- Solver
- Pattern Database


## Inheritance

Creating specialized classes from common base classes.


## Virtual Functions and Abstract Classes

Used for defining flexible interfaces between components.


## Operator Overloading

Custom operators are implemented for easier comparison and manipulation of cube states.

---

# ⚙️ Additional Concepts Implemented

## Custom Hash Functions

Since cube states are stored in hash-based containers, custom hashing is implemented for efficient lookup.

Example:

```
unordered_map<CubeState, Value>
```

---

## Bit Manipulation

Cube information is compressed using bits to reduce memory usage and improve performance.

---

## File Handling

The project supports:

- Saving generated databases
- Loading precomputed data
- Persisting solver information

---

## Black Box Concept

The project demonstrates the idea of abstraction.

A component can be treated as a black box:

```
Input
  |
  v
Permutation Indexer
  |
  v
Output
```

The internal implementation does not matter as long as the expected input-output behavior is maintained.

---
