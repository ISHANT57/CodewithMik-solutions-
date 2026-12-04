# CodewithMik solutions (Python)

Python conversions of codestorywithMIK's C++ DSA solutions, grouped by pattern, each with a small self-test.

> **Source and credit:** the problems, approaches and original C++ code come from
> **codestorywithMIK** ([MAZHARMIK/Interview_DS_Algo](https://github.com/MAZHARMIK/Interview_DS_Algo)).
> This repo only ports them to Python for my own practice. Each file keeps the original header
> (video link, company tags, LeetCode/GfG link).

![Python](https://img.shields.io/badge/python-3-blue) ![Solutions](https://img.shields.io/badge/solutions-286-informational)

## What it is

A personal practice repo: 286 LeetCode/GfG solutions rewritten from C++ to Python while working through
the codestorywithMIK playlists (binary search, sliding window, two pointers, graphs). Every solution file
ends with an `if __name__ == "__main__":` block of `assert`s on sample inputs and prints `OK` when they pass.

## Contents

| Folder | Files | What's inside |
|---|---|---|
| [`python_solutions/`](python_solutions) | 50 | Binary Search playlist, numbered `01_` to `50_` in playlist order |
| [`python_solutions_sliding_window/`](python_solutions_sliding_window) | 59 | Sliding window problems (subfolders `Sliding Window/`, `Leetcode Easy/`) |
| [`python_solutions_two_pointers/`](python_solutions_two_pointers) | 25 | Two pointers problems (subfolder `Leetcode Easy/`) |
| [`python_solutions_graph/`](python_solutions_graph) | 152 | Graph problems: 50 at the top level plus subfolders `BFS_DFS` (32), `Dijkstra'a Based Problems` (22), `Disjoint Set` (20), `Topological Sorting` (13), `Floyd Warshall` (6), `Bellman-Ford Based Problems` (3), `Euler` (3), `Multi-Source BFS` (2), `Easy` (1) |
| [`categorized/`](categorized) | 286 copies | The same solutions copied into `by_difficulty/` (Easy 16, Medium 190, Hard 80) and `by_pattern/`; full list in [`categorized/INDEX.md`](categorized/INDEX.md) |
| [`shots/`](shots) | 52 PNGs | Screenshots taken from the videos |

### Patterns in `categorized/by_pattern/`

| Topic | Sub-patterns (count) |
|---|---|
| Binary Search (50) | Classic and boundary (5), Rotated sorted array (5), Peak / mountain (3), 2D matrix and partition (2), Sort + binary search per element (6), Value space, count <= mid (3), Answer: minimize the maximum (14), Answer: maximize the minimum (8), Answer + graph/grid check (2), + sliding window / prefix sums (2) |
| Sliding Window (59) | Fixed size (16), Fixed + frequency map (4), Fixed + monotonic deque (4), Variable: longest valid (13), Variable: shortest valid (5), Counting subarrays, at most / exactly K (12), Prefix state + hashmap (3), Bit tricks / parity (2) |
| Two Pointers (25) | Opposite ends (10), Sliding window with two pointers (6), Greedy scan / run counting (5), Two arrays / monotonic scan (3), Read / write pointers (1) |
| Graph (152) | Union-Find (20), Dijkstra weighted shortest path (18), Connectivity BFS/DFS (14), Topological sort (13), Tree as graph (13), Grid DFS/BFS (11), Implicit graph BFS (11), Dijkstra / 0-1 BFS on grid (9), Functional graph and cycles (8), Floyd-Warshall (6), Path enumeration / graph copy (6), Degree counting (5), MST (5), Euler path (4), Bellman-Ford (3), Bipartite (3), Multi-source BFS (2), SCC (1) |

## Tech

Python 3, standard library only (`typing`, `collections`, `heapq`, ...). No dependencies.

## How to run

Run any file directly; it prints `OK` if its sample asserts pass:

```bash
python python_solutions/11_Koko_Eating_Bananas.py
python "python_solutions_graph/Bipartite Graph.py"
```

To submit on LeetCode, paste the `Solution` class (without the `__main__` block).
