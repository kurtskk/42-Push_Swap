This project has been created as part of the 42 curriculum by kgagliar.

# push_swap

## Description

push_swap is an Algorithm project from the 42 curriculum. The goal is to sort a stack of integers using only two stacks — `a` and `b` — and a limited set of operations, producing the shortest possible sequence of moves. The program reads a list of integers from the command line and prints to stdout the exact operations needed to sort stack `a` in ascending order.

The project enforces understanding of algorithm complexity, data structures, and the tradeoffs between different sorting strategies depending on input size.

## Project Structure

```
push_swap/
├── src/              # Sorting logic, operations, parsing, and utilities
├── lib/libft/        # Custom C library (libft) built from scratch
├── push_swap.h       # Main header — structs and function prototypes
└── Makefile
```

## Operations

The only way to manipulate the stacks is through these 11 operations:

| Operation | Description |
|-----------|-------------|
| `sa` / `sb` | Swap the two top elements of stack a or b |
| `ss` | `sa` and `sb` simultaneously |
| `pa` / `pb` | Push the top element of one stack to the other |
| `ra` / `rb` | Rotate stack upward — top goes to bottom |
| `rr` | `ra` and `rb` simultaneously |
| `rra` / `rrb` | Reverse rotate — bottom goes to top |
| `rrr` | `rra` and `rrb` simultaneously |

The combined operations (`ss`, `rr`, `rrr`) execute two rotations in a single instruction without printing both — this is handled by the `silent_*` variants internally.

## Sorting Strategies

Small inputs and large inputs require fundamentally different approaches. A single algorithm that works well for 500 numbers is wasteful for 3.

| Input size | Strategy |
|------------|----------|
| 2 elements | Single `sa` if out of order |
| 3 elements | Hardcoded decision tree — max 2 operations |
| 4 elements | Bring minimum to top, push to `b`, sort 3, push back |
| 5 elements | Push 2 minimums to `b`, sort remaining 3, push back |
| 6+ elements | Index normalization + Radix Sort (bit by bit) |

### Small Sorts vs Radix Sort

**Small Sorts** use hardcoded sequences that cover every possible arrangement of 2–5 elements. Since the number of permutations is fixed and small, it's always possible to reach the sorted state in a known minimum number of steps.

**Radix Sort** works differently. Before sorting, `normalize_stack` assigns each node an index from 0 to n-1 based on its rank among all values. This transforms arbitrary integers into a clean, contiguous range. Then `radix_sort` iterates bit by bit over those indices — if the current bit is 0, the element goes to `b`; if it's 1, it stays in `a` via `ra`. After processing all elements, everything in `b` is pushed back to `a`. This repeats for each bit until the stack is sorted.

### Why Radix Sort?

Radix Sort was chosen for larger inputs because it is predictable and scales well. It does not require comparisons between elements and its number of operations grows with O(n × bits), which is manageable within the operation limits required by the 42 subject.

## Data Structure

Both stacks are implemented as doubly linked lists using the `t_node` struct:

```c
typedef struct s_node
{
    int             content;  // original integer value
    struct s_node   *next;
    struct s_node   *prev;
    int             index;    // normalized rank, used by Radix Sort
}   t_node;
```

Using a doubly linked list allows both forward and backward traversal, which is essential for operations like `rra` and `rrb` that need to reach the last node efficiently.

## Error Handling

The program writes `Error` to stderr and exits cleanly — freeing all allocated memory — on:

- Non-integer or invalid input (letters, symbols)
- Integer overflow (outside the `int` range)
- Duplicate values in the input

## Instructions

### Compile

```bash
make
```

### Run

```bash
./push_swap 3 1 4 1 5 9 2 6
```

Or with a quoted string:

```bash
./push_swap "3 1 4 1 5 9 2 6"
```

The program outputs the sequence of operations to stdout. No output means the input was already sorted.

### Clean

```bash
make clean    # removes object files
make fclean   # removes object files and binary
make re       # full rebuild
```

## Resources

- [Push Swap — The least amount of moves](https://medium.com/@jamierobertdawson/push-swap-the-least-amount-of-moves-with-two-stacks-d1e76a71789a)
- [Radix Sort explained](https://www.geeksforgeeks.org/radix-sort/)
- [push_swap Visualizer](https://github.com/o-reo/push_swap_visualizer)
