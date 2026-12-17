# CI2026_lab4

Lab 4 of the Computational Intelligence course at Politecnico di Torino (2026): Klotski, solved with BFS and A*.

## The problem

The board has rectangular pieces and some empty cells. In one move, one piece slides by one cell (up, down, left or right) into empty cells. The goal is to bring piece A to the exit on the bottom edge, so that A covers the exit columns on the last row, using as few moves as possible.

`klotski_problems.txt` holds six problems, P01 to P06. Each one gives the board size, the exit columns, the target piece and the board itself, with one token per cell: `.` is an empty cell, and cells with the same name form one piece.

## How the notebook works

- State: the top-left corner of every piece. Names and sizes never change, so they are stored in the problem, not in the state.
- `get_moves` tries the four directions for every piece and keeps a move when all the new cells are empty or belong to the same piece.
- `key`: when two pieces of the same size swap places, the board looks the same. The key stores the size and position of each piece, sorted, instead of its name, so the search recognises a board it has already seen even when the names are different. Only A keeps its own place.
- BFS: every move costs 1, so the first path BFS finds to the goal is the shortest one.
- A*: priority is the number of moves so far plus the distance of A from the exit (rows down plus columns to the side). A moves by at most one cell per move, so this guess never overestimates and A* also finds the shortest path.

## Results

| Problem | Moves | States seen by BFS | States seen by A* |
|---|---|---|---|
| P01 | 8 | 141 | 121 |
| P02 | 18 | 266 | 259 |
| P03 | 45 | 2,153 | 2,129 |
| P04 | 116 | 24,098 | 23,934 |
| P05 | 179 | 40,469 | 39,215 |
| P06 | no solution | | |

BFS and A* always agree on the number of moves. A* sees only a few fewer states, because most moves in Klotski are spent moving other pieces out of the way, and the distance of A does not count those moves.

P06 has no solution: BFS visits every board that can be reached from the start, and none of them has A on the exit.

The `key` matters most on the larger boards. On P04, a BFS that keeps piece names in the key sees 10,954,174 boards, needs about 2.5 GB of memory and runs for several minutes. With sizes in the key it sees 24,098 boards, about 450 times fewer, and finishes in under a second.

## Running it

Open `lab4_klotski.ipynb` in Jupyter or Google Colab with `klotski_problems.txt` in the same folder. It uses only the Python standard library and solves all six problems in a few seconds.
