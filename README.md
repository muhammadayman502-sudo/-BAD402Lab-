# -BAD402Lab-

Python programs for the BAD402 lab. Each program is a single file. Run one from a terminal with `python` and its exact file name, for example `python TSP.py`. Some names end in `.py.py`, so type them in full.

## Contents

| File | What it does | Method |
|---|---|---|
| `8QueenProblem.py.py` | Checks a board typed by the user for a valid 8-Queens placement | Column and diagonal check |
| `AoSearch.py.py` | Finds a path between two states in a directed graph | Best-first search (cost + heuristic) |
| `AStarSerach.py.py` | Finds the cheapest path in a small built-in example graph | A* search |
| `TSP.py` | Finds a round trip that visits every city | Nearest neighbor |
| `WaterjugProblem.py.py` | Measures a target amount of water using two jugs | Depth-first search |

`.git/` holds the Git history of this folder. `README.md` is this file.

## 8QueenProblem.py.py

The user types an 8x8 board, one row per line, with `1` for a queen and `0` for an empty square. The program first checks that there are exactly 8 queens. Then it checks each queen for conflicts in its column and in both diagonals above it. If the board passes, it prints `Valid 8-Queens solution!`.

The file also has `solve_queens` (a backtracking solver) and `print_board`. Neither is called, so the program checks a board but does not find one.

## AoSearch.py.py

The file name and the function name say AO*, but the search is really a best-first search on a graph, the same idea as A*. Each node gets a priority equal to the cost so far (g) plus a heuristic estimate (h), and the node with the lowest priority is expanded first. Real AO* works on AND-OR graphs, and this code does not.

The user enters the number of edges, then each edge as `u v cost`. Edges are one-way, so `A B 2` means a move from A to B that costs 2. Then the start and goal states are entered. The heuristic values are typed into the code for the states A, B, C, D, E and G only.

The output is the list of moves from start to goal, or `No path found.`

## AStarSerach.py.py

A general A* search. The function `astar_search` does not depend on one problem. The caller passes in a goal test, a successor function (the next states and their costs) and a heuristic. The `__main__` part sets up a small example with states A, B, C and D, start A and goal D. Nothing is typed by the user.

The output for this example is:

```
Path found:
Action: Move to B, State: B
Action: Move to D, State: D
```

So the path is A -> B -> D, with cost 3. The path A -> B -> C -> D also costs 3, so there is a tie.

## TSP.py

Travelling Salesman Problem: visit every city once, come back to the start, and keep the total distance as short as possible. The program uses the nearest neighbor method. It starts at the first city, always moves to the nearest city not yet visited, and finally returns to the start. This is fast, but it does not always give the shortest tour.

The user enters the number of cities, the city names, then the distance for each pair of cities, one pair per line (for example `A B 2`). The output is the tour and the total distance.

## WaterjugProblem.py.py

The user enters the capacity of two jugs and a target amount. The program searches over states (amount in jug 1, amount in jug 2). From each state it tries six moves: fill a jug, empty a jug, or pour one jug into the other. It uses depth-first search: it follows one path as far as it can, goes back when a path is stuck, and skips states it has already seen.

It prints each new state it tries and stops when a jug holds the target amount. The path it finds is not always the shortest. For example, jugs of 3 and 5 liters can measure 4 liters.
