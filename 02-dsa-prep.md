# DSA Preparation Plan

Target: ~150-180 problems over 12 weeks, then ongoing timed practice through Stage 4. Quality of understanding matters more than raw count — you should be able to explain *why* a pattern applies, not just recall a solution.

## Method
- Use one platform consistently (LeetCode is fine) and track every problem: date, time taken, whether you solved it independently or needed hints, and the pattern it belongs to.
- Re-attempt problems you struggled with after 1 week and again after 3 weeks (spaced repetition beats solving 300 problems once each).
- After Week 8, start doing problems **timed** (25 min for medium, 35-40 for hard) to build interview-realistic speed.

## Weekly problem targets

| Weeks | Topic | Problems (approx) |
|---|---|---|
| 1-2 | Arrays, strings, hashing | 15 |
| 3-4 | Two pointers, sliding window, sorting | 15 |
| 5-6 | Linked lists, stacks, queues | 12 |
| 5-6 | Trees (BST, traversals, balanced trees) | 15 |
| 7-8 | Graphs (BFS/DFS, union-find, topological sort) | 18 |
| 7-8 | Backtracking | 10 |
| 9-10 | Dynamic programming (1D, 2D, knapsack variants) | 25 — this is the highest-yield category, don't shortcut it |
| 11 | Heaps, priority queues, tries | 15 |
| 12 | Advanced graphs (Dijkstra, Bellman-Ford, MST) | 10 |
| 13-14 | Mixed timed practice, weak-area review | 20-25 |

## Priority pattern list, in detail (senior interviews lean heavily on these)

**1. Sliding window**
- Fixed-size window (max sum subarray of size k) and variable-size window (longest substring without repeating characters)
- Know when to shrink vs grow the window, and how to track window state efficiently (frequency maps, running sums)

**2. Two pointers**
- Opposite-direction pointers (sorted array pair sum, container with most water)
- Same-direction/fast-slow pointers (cycle detection, removing duplicates in place)
- Partitioning (Dutch national flag problem)

**3. BFS/DFS on graphs and grids**
- BFS for shortest path in unweighted graphs, level-order traversal
- DFS for connectivity, cycle detection, path existence
- Grid-based BFS/DFS (island counting, flood fill, maze shortest path)
- Multi-source BFS (e.g., rotting oranges style problems)

**4. Topological sort**
- Kahn's algorithm (BFS-based, using in-degree) and DFS-based topological sort
- Cycle detection in directed graphs as a byproduct
- Applications: build/task scheduling, course prerequisite problems

**5. Union-Find (disjoint set)**
- Union by rank/size, path compression — know why these optimizations matter for near-constant-time operations
- Applications: connected components, cycle detection in undirected graphs, Kruskal's MST

**6. Binary search on answer (not just sorted arrays)**
- Recognizing when a problem's answer space is monotonic even if the input isn't sorted
- Classic examples: minimizing the maximum (allocate books/split array), finding a threshold value

**7. Dynamic programming — the highest-yield category, break it down properly**
- 0/1 knapsack and variants (subset sum, partition equal subset sum, target sum)
- Unbounded knapsack (coin change, rod cutting)
- Longest common subsequence / longest increasing subsequence and their variants (edit distance, LCS-based diff problems)
- Interval DP (matrix chain multiplication, burst balloons, palindrome partitioning)
- DP on trees and DP on grids (unique paths, minimum path sum)
- State-space DP (bitmask DP for small n, e.g. traveling salesman-style problems)
- Know how to identify a DP problem: overlapping subproblems + optimal substructure — practice explaining this identification out loud

**8. Heaps / priority queues**
- Top-K problems (kth largest element, k closest points)
- Merge K sorted lists/arrays using a heap
- Two-heap technique (median from a data stream)

**9. Tries**
- Prefix-based search (autocomplete, word search)
- Trie construction and traversal, memory tradeoffs vs hash-based approaches

**10. Backtracking with pruning**
- Subsets, permutations, combinations — the standard templates for each
- Constraint satisfaction (N-Queens, Sudoku solver)
- Pruning strategies to avoid exponential blowup (early termination, sorting inputs first)

**11. Trees (don't skip — foundational for many of the above)**
- Traversals: inorder, preorder, postorder (recursive and iterative), level-order (BFS)
- BST properties and operations: insert, delete, validate, find kth smallest
- Balanced trees conceptually (AVL, Red-Black) — know why they exist, not necessarily how to implement rebalancing
- Lowest common ancestor, tree diameter, path-sum problems

**12. Linked lists**
- Reversal (iterative and recursive), cycle detection (Floyd's algorithm), merging sorted lists
- Fast-slow pointer applications (finding the middle, detecting cycles)

**13. Advanced graphs**
- Dijkstra's algorithm for shortest path with non-negative weights
- Bellman-Ford for graphs with negative weights, and cycle detection
- Minimum Spanning Tree: Kruskal's (with Union-Find) and Prim's algorithms

## What "senior-level" DSA rounds actually test (beyond correctness)
- **Communication**: think out loud, clarify constraints, state complexity before coding
- **Code quality**: clean variable names, modular functions, handling edge cases without being prompted
- **Optimization discussion**: after a working solution, can you discuss a better time/space tradeoff even without fully implementing it?

## Weekly rhythm
- Weekdays: 1-2 problems/day, focused on the week's pattern, untimed initially
- Weekends: longer session — 4-6 problems, mix of new pattern + review of a struggled problem from 1-2 weeks ago

## Mock interview cadence (starts Week 15, per master roadmap)
- 2x/week with a peer or platform, alternating easy-medium and medium-hard difficulty
- After each mock: write down exactly what slowed you down (pattern recognition? edge cases? syntax?) and target that specifically next session

## Tracking template (copy into a spreadsheet)

| Date | Problem | Pattern | Time taken | Solved independently? | Review date +1wk | Review date +3wk |
|---|---|---|---|---|---|---|
