<div align="center">

# push_swap

**Sorting a stack of integers with a limited set of operations, in as few moves as possible.**

[![Language](https://img.shields.io/badge/Language-C-555555?style=flat-square)](#)
[![Topic](https://img.shields.io/badge/Topic-Algorithms-555555?style=flat-square)](#)
[![School](https://img.shields.io/badge/School-1337_·_42_Network-000000?style=flat-square)](#)
[![Status](https://img.shields.io/badge/Status-Completed-555555?style=flat-square)](#)

</div>

---

https://github.com/AyoubLafdili/SWAP_PUSH/assets/132847230/e0350898-53f2-427a-b0d8-a8bc337b73b1

---

## 01 / Overview

Push Swap is a sorting algorithm written in C that efficiently organises a stack of integers through a set of predefined operations.
The goal of the algorithm is to minimise the number of operations needed to sort the stack ensuring an efficient sorting process.

There are two stacks, `a` and `b`. The numbers start in `a`, and `b` is empty. The program prints the list of operations that sorts `a` in ascending order.

**Bonus:** a `checker` program that reads a list of operations and checks whether they really sort the stack.

## 02 / Objectives

- Design a sorting algorithm under strict rules
- Think about cost: always pick the cheapest next move
- Work with linked lists
- Validate input carefully: non-integers, overflow, duplicates

## 03 / Technical Stack

| Technology | Purpose |
|:-----------|:--------|
| C | Core implementation |
| Linked lists | Represent the two stacks |
| libft | My own C library |
| Make | Build system |

## 04 / Project Structure

```text
push_swap/
├── mandatory/      # push_swap
│   ├── main.c          # Entry point, picks the sort
│   ├── parsing.c       # Input checks
│   ├── sort_three.c    # Sorts 3 numbers
│   ├── sort_rest.c     # Main algorithm
│   ├── set_target.c    # Finds each number's place in a
│   ├── get_cost.c      # Finds the cheapest move
│   └── swap_* / push_* / rotate_* / rev_rotate_*
├── bonus/          # checker
├── libft/
└── Makefile
```

## 05 / How It Works

**Operations**

| Op | Action |
|:---|:-------|
| `sa` `sb` `ss` | Swap the top two numbers |
| `pa` `pb` | Push the top number to the other stack |
| `ra` `rb` `rr` | Rotate up: the first number becomes the last |
| `rra` `rrb` `rrr` | Rotate down: the last number becomes the first |

**Algorithm**

- **2 or 3 numbers:** a fixed set of moves, at most 2 operations.
- **More than 3:**
  1. Push everything to `b` except 3 numbers. Smaller numbers are rotated to the bottom of `b`, which pre-sorts it a little.
  2. Sort the 3 numbers left in `a`.
  3. For each number in `b`, find its **target**: its correct place in `a`.
  4. Compute the **cost** of bringing each number and its target to the top, and pick the cheapest one. `rr` and `rrr` move both stacks at once to save moves.
  5. Push it back to `a`, and repeat until `b` is empty.
  6. Rotate `a` until the smallest number is on top.

**Results** (20 random runs each):

| Numbers | Average ops | Max ops | Subject limit (100%) |
|:--------|:------------|:--------|:---------------------|
| 3 | 1 | 2 | 3 |
| 5 | 8 | 11 | 12 |
| 100 | 612 | 674 | 700 |
| 500 | 4797 | 5048 | 5500 |

## 06 / Installation

1. Clone the PUSH_SWAP repo to your local:

   ```bash
   git clone https://github.com/AyoubLafdili/push_swap.git
   cd push_swap
   ```

2. To compile the push_swap program run the following:

   ```bash
   make            # builds push_swap
   make bonus      # builds checker
   ```

## 07 / Usage

To use it, here is the general syntax:

```bash
./push_swap <integer_numbers>
```

> [!NOTE]
> ***Integers numbers must be***: Non duplicated, In range of type (int)

Any invalid input prints `Error`.

**Example**

```bash
./push_swap 2 1 3 6 5 8
```

**Check the result with the checker**

```bash
ARG="4 67 3 87 23"; ./push_swap $ARG | ./checker $ARG
# OK
```

## 08 / Testing

There are no automated tests. Use the `checker` to verify the output, and count operations with `wc -l`:

```bash
ARG=$(shuf -i 1-1000 -n 100 | tr '\n' ' '); ./push_swap $ARG | wc -l
```

Edge cases: already sorted input, duplicates, non-numbers, and values outside the `int` range.

## 09 / Challenges

- **Staying under the limits:** a simple sort uses far too many moves. Calculating the cost of every possible move and always choosing the cheapest kept the counts low.
- **Saving moves:** when both stacks need to rotate the same way, `rr` or `rrr` does both in one operation.

## 10 / Resources

- [Program algorithm](https://medium.com/@ayogun/push-swap-c1f5d2d41e97)
- [Linked lists](https://bit.ly/3V7fyVA)

## 11 / Author

<img src="https://images.weserv.nl/?url=github.com/AyoubLafdili.png&w=96&h=96&fit=cover&mask=circle" width="32" align="center" alt=""> &nbsp;**Ayoub Lafdili** · 1337 Coding School · 42 Network

[@AyoubLafdili](https://github.com/AyoubLafdili)

---

<div align="center">

<sub>push_swap · 1337 Coding School · 42 Network</sub>

</div>
