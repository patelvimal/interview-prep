# Hybrid DSA Pattern Handbook (Python)

Companion reference to `staff-ai-prep-tracker.md`. Built for **depth + blind recognition**: foundations first, then 14 pattern families with trigger phrases, invariants, Python templates, pitfalls, and curated problem ladders (~115 problems).

---

## 0. Meta-Skills (Read in Week 1, review monthly)

### Constraints -> Target Complexity

| Input size `n` | Typical acceptable complexity | Likely pattern families |
|---|---|---|
| `n <= 12` | `O(n!)` or `O(2^n)` | Backtracking, permutations, bitmask DP |
| `n <= 20-25` | `O(2^n)` or `O(n * 2^n)` | Backtracking, subset/bitmask DP |
| `n <= 100-500` | `O(n^3)` | Floyd-Warshall, 3-nested DP, interval DP |
| `n <= 2,000-5,000` | `O(n^2)` | 2-D DP, pair comparisons, simple graph |
| `n <= 10^5` | `O(n log n)` or `O(n)` | Sorting, Binary Search, Heap, Greedy, D&C, Two Pointers, Sliding Window, Hashing, Monotonic Stack, Union-Find |
| `n >= 10^7` or answer range up to `10^9` | `O(log n)` or `O(1)` | Binary Search (incl. on answer), Math, Bit manipulation |

### The 5-Step Interview Loop
1. **Clarify & examples (3m):** input types, empty/single-element, duplicates, negatives, sorted?, mutability, return value.
2. **Brute force & BUD (3m):** state naive solution, then look for **B**ottlenecks, **U**nnecessary work, **D**uplicated work.
3. **Pattern + Invariant (4m):** name the pattern and state *why* it never misses the optimal answer.
4. **Code cleanly in Python (15m):** meaningful names, helper functions, guard clauses.
5. **Dry-run & edge cases (5m):** trace small input + empty + 1-item + duplicates + boundary values; state exact time & space.

### Recursion & Call-Stack Mental Model
- Every recursive function needs: (1) **Base case** (smallest valid/invalid input), (2) **Trust the leap of faith** (assume recursive call solves smaller subproblem), (3) **Combine** result.
- Space complexity includes the call stack (`O(depth)`).

### DP 4-Step Ladder
1. Define `dp(state)` in plain English (what does it return?).
2. Write brute-force recursion + base cases.
3. Add `@lru_cache(None)` (top-down memoization) -> verify state count x work per state.
4. Convert to bottom-up tabulation (flip dependency order) -> optimize space if only previous row/2 vars needed.

---

## Family 1: Hashing (Week 1)
- **Prerequisite:** Build a simple HashMap with chaining in Python.
- **Triggers:** "pair/complement that sums to K", "duplicates", "anagrams / grouping", "frequency / top K", "subarray sum equals K (with negatives!)".
- **Invariant:** Trading `O(n)` space for `O(1)` average lookup eliminates an inner `O(n)` scan. For prefix-sum + map: `prefix[j] - prefix[i] == k` means `prefix[i] == prefix[j] - k`.
- **Template (Prefix Sum + Hash Map):**
```python
from collections import defaultdict

def subarray_sum_equals_k(nums: list[int], k: int) -> int:
    counts = defaultdict(int)
    counts[0] = 1  # empty prefix
    prefix = ans = 0
    for x in nums:
        prefix += x
        ans += counts[prefix - k]
        counts[prefix] += 1
    return ans
```
- **Pitfalls:** Forgetting `counts[0] = 1`; using Sliding Window when numbers can be negative (use Prefix Sum + Map instead); mutable list as dict key (use `tuple`).
- **Ladder:** Worked: Two Sum, Group Anagrams, Subarray Sum Equals K · Guided: Contains Duplicate, Valid Anagram · Independent: Top K Frequent Elements, Longest Consecutive Sequence · Disguised: Valid Sudoku, Encode and Decode Strings.
- **Exit:** Solve unseen prefix-sum + map Medium in <= 25m without confusing it with Sliding Window.

---

## Family 2: Array & String Scanning — Two Pointers & Sliding Window (Week 2)
- **Triggers:**
  - *Opposite-end Two Pointers:* sorted array, palindrome, pair/triplet sum, container area.
  - *Same-direction / Sliding Window:* "contiguous subarray/substring", "longest/shortest window with condition", "at most K distinct", all non-negative sums.
- **Invariant:**
  - *Opposite-end:* moving the limiting pointer cannot skip a better answer.
  - *Sliding Window:* `right` expands to satisfy/explore; `left` shrinks only while the window violates the constraint (or while valid, for shortest-window problems).
- **Template (Variable Sliding Window — Longest):**
```python
from collections import Counter

def longest_window(s: str, k: int) -> int:
    freq = Counter()
    left = best = 0
    for right, ch in enumerate(s):
        freq[ch] += 1
        while not is_valid(freq, right - left + 1, k):
            freq[s[left]] -= 1
            if freq[s[left]] == 0:
                del freq[s[left]]
            left += 1
        best = max(best, right - left + 1)
    return best
```
- **Pitfalls:** Deleting zero-count keys when checking `len(freq)`; off-by-one in window length (`right - left + 1`); duplicate skipping in 3Sum.
- **Ladder:** Worked: 3Sum, Longest Substring Without Repeating Characters · Guided: Valid Palindrome, Two Sum II, Best Time to Buy & Sell Stock · Independent: Container With Most Water, Longest Repeating Character Replacement, Permutation in String · Disguised/Stretch: Trapping Rain Water, Minimum Window Substring (W10).

---

## Family 3: Stack & Monotonic Stack (Week 2)
- **Triggers:** "matching brackets / nested structure", "next greater / smaller element", "span / days until warmer", "histogram / largest rectangle", "evaluate expression".
- **Invariant (Monotonic Stack):** Stack stores indices whose answer hasn't been found yet, kept strictly increasing or decreasing. When a new element breaks monotonicity, it resolves all popped indices in `O(1)` amortized time (each index pushed & popped at most once -> `O(n)` total).
- **Template (Next Greater Element):**
```python
def next_greater(nums: list[int]) -> list[int]:
    res = [0] * len(nums)
    stack: list[int] = []  # indices, decreasing values
    for i, x in enumerate(nums):
        while stack and nums[stack[-1]] < x:
            j = stack.pop()
            res[j] = i - j  # or x
        stack.append(i)
    return res
```
- **Pitfalls:** Storing values instead of indices; `<` vs `<=` with duplicates; forgetting sentinel value `0` at end of histogram.
- **Ladder:** Worked: Daily Temperatures · Guided: Valid Parentheses, Min Stack · Independent: Evaluate RPN, Car Fleet · Stretch: Largest Rectangle in Histogram, Sliding Window Maximum (monotonic deque, W10).

---

## Family 4: Binary Search & Binary Search on Answer (Week 3)
- **Triggers:** "sorted / rotated array", "`O(log n)` required", **"minimize the maximum / maximize the minimum"**, "minimum speed/capacity to finish within D days", any monotonic `feasible(mid)` predicate (`False, False, ..., True, True`).
- **Invariant:** The answer always lies inside `[lo, hi]`. Every iteration strictly shrinks `[lo, hi]` without discarding the true boundary.
- **Template (First True — Binary Search on Answer):**
```python
def first_true(lo: int, hi: int, feasible) -> int:
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if feasible(mid):
            hi = mid        # mid could be the answer
        else:
            lo = mid + 1    # mid is definitely too small
    return lo
```
- **Pitfalls:** Infinite loop when using `lo = mid` without `mid = (lo + hi + 1) // 2`; wrong initial `[lo, hi]` bounds (`max(weights)` to `sum(weights)`).
- **Ladder:** Worked: Koko Eating Bananas · Guided: Binary Search, Search a 2D Matrix, Find First & Last Position · Independent: Find Min in Rotated Sorted Array, Search in Rotated Sorted Array, Capacity To Ship Packages · Disguised: Time Based KV Store (W5).

---

## Family 5: Linked List (Week 3)
- **Prerequisite:** Build a Doubly Linked List from scratch.
- **Triggers:** "in-place pointer manipulation", "reverse list / k-group", "cycle detection", "middle of list", "merge sorted lists".
- **Invariant:** A `dummy = ListNode(0, head)` node eliminates head-special-case bugs. Fast/slow pointers (`2x` vs `1x`) meet inside a cycle and find the midpoint in one pass.
- **Template (In-Place Reversal):**
```python
def reverse_list(head):
    prev, curr = None, head
    while curr:
        nxt = curr.next
        curr.next = prev
        prev, curr = curr, nxt
    return prev
```
- **Pitfalls:** Losing `curr.next` before reassigning; forgetting to terminate tail (`tail.next = None`) causing cycles; mutating `head` instead of returning `dummy.next`.
- **Ladder:** Worked: Reverse Linked List, Linked List Cycle II · Guided: Merge Two Sorted Lists, Remove Nth Node From End · Independent: Reorder List, Copy List with Random Pointer.

---

## Family 6: Trees & Tries (Week 4)
- **Prerequisite:** Build a Trie from scratch.
- **Triggers:** hierarchical data, path/depth/diameter, level-by-level, BST ordering, prefix search / autocomplete.
- **Invariant:**
  - *Bottom-up DFS (postorder):* child returns info (height, sum, valid) -> parent combines & updates global answer.
  - *Top-down DFS (preorder):* parent passes constraints down (min/max bounds for BST, path so far).
- **Template (Bottom-Up DFS — Diameter):**
```python
def diameter_of_binary_tree(root) -> int:
    best = 0
    def height(node) -> int:
        nonlocal best
        if not node:
            return 0
        lh, rh = height(node.left), height(node.right)
        best = max(best, lh + rh)
        return 1 + max(lh, rh)
    height(root)
    return best
```
- **Pitfalls:** Confusing node count vs edge count; forgetting `nonlocal`; checking BST only against immediate child instead of `(low, high)` ancestor bounds.
- **Ladder:** Worked: Diameter of Binary Tree, Implement Trie · Guided: Max Depth, Invert Binary Tree, Level Order Traversal · Independent: Right Side View, Balanced Binary Tree, Validate BST, Kth Smallest in BST, LCA of Binary Tree · Disguised/Stretch: Construct from Preorder/Inorder, Serialize & Deserialize, Add & Search Words.

---

## Family 7: Heaps / Priority Queue (Week 5)
- **Prerequisite:** Build a Min-Heap (`push`, `pop`, `heapify`) in Python.
- **Triggers:** "top K / Kth largest", "merge K sorted", "streaming median", "repeatedly pick smallest/largest", "task scheduling".
- **Invariant:** Maintain a min-heap of size `k` for Top-K largest (`O(n log k)`). For streaming median, keep `max_heap` (lower half, negated in Python) and `min_heap` (upper half) balanced within size 1.
- **Template (Two Heaps — Streaming Median):**
```python
import heapq

class MedianFinder:
    def __init__(self):
        self.lo = []  # max-heap (negated)
        self.hi = []  # min-heap

    def addNum(self, num: int) -> None:
        heapq.heappush(self.lo, -num)
        heapq.heappush(self.hi, -heapq.heappop(self.lo))
        if len(self.hi) > len(self.lo):
            heapq.heappush(self.lo, -heapq.heappop(self.hi))

    def findMedian(self) -> float:
        if len(self.lo) > len(self.hi):
            return float(-self.lo[0])
        return (-self.lo[0] + self.hi[0]) / 2.0
```
- **Pitfalls:** Python `heapq` is min-heap only (negate for max-heap); tuple tie-breaking crashes on uncomparable objects (add a unique counter `(priority, idx, obj)`).
- **Ladder:** Worked: Find Median from Data Stream · Guided: Kth Largest Element, K Closest Points · Independent: Task Scheduler, Merge k Sorted Lists.

---

## Family 8: Intervals & Sweep Line (Week 5)
- **Triggers:** "overlapping intervals / meetings / booking", "merge ranges", "minimum rooms / arrows", "free time".
- **Invariant:** Sort by start time for merging/room-counting; sort by **end time** for maximum non-overlapping intervals (greedy earliest finish).
- **Template (Merge Intervals):**
```python
def merge(intervals: list[list[int]]) -> list[list[int]]:
    intervals.sort(key=lambda x: x[0])
    out = [intervals[0]]
    for s, e in intervals[1:]:
        if s <= out[-1][1]:
            out[-1][1] = max(out[-1][1], e)
        else:
            out.append([s, e])
    return out
```
- **Pitfalls:** Sorting by start when end-time greedy is required; tie-breaking at same timestamp in sweep line (process end `-1` before start `+1` if touching intervals don't overlap).
- **Ladder:** Worked: Merge Intervals · Guided: Insert Interval · Independent: Non-overlapping Intervals, Meeting Rooms II, Min Arrows to Burst Balloons.

---

## Family 9: Graphs (Weeks 6–7)
- **Prerequisite:** Build Union-Find with path compression + union by rank from scratch.
- **Triggers:**
  - *Grid DFS/BFS:* islands, flood fill, shortest path in unweighted grid.
  - *Multi-source BFS:* "simultaneous spread", "distance to nearest 0 / rotten orange".
  - *Topological Sort:* "prerequisites / dependencies / build order" (DAG).
  - *Union-Find:* "connected components / redundant edge / merging accounts".
  - *Dijkstra:* "shortest path with non-negative weights".
  - *MST:* "connect all points with minimum total cost".
- **Template (Kahn's Topological Sort + Dijkstra):**
```python
from collections import deque
import heapq

def topo_sort(n: int, edges: list[tuple[int, int]]) -> list[int]:
    adj = [[] for _ in range(n)]
    indeg = [0] * n
    for u, v in edges:
        adj[u].append(v); indeg[v] += 1
    q = deque(i for i in range(n) if indeg[i] == 0)
    order = []
    while q:
        u = q.popleft()
        order.append(u)
        for v in adj[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                q.append(v)
    return order if len(order) == n else []

def dijkstra(n: int, adj: list[list[tuple[int, int]]], src: int) -> list[int]:
    dist = [float("inf")] * n
    dist[src] = 0
    pq = [(0, src)]
    while pq:
        d, u = heapq.heappop(pq)
        if d > dist[u]:
            continue  # stale entry
        for v, w in adj[u]:
            if d + w < dist[v]:
                dist[v] = d + w
                heapq.heappush(pq, (dist[v], v))
    return dist
```
- **Pitfalls:** Marking visited on *pop* instead of *push* in BFS (causes duplicate queue explosion); forgetting stale-entry check in Dijkstra; using Dijkstra with negative weights.
- **Ladder:** Worked: Rotting Oranges, Course Schedule II, Network Delay Time · Guided: Number of Islands, Max Area, Clone Graph, 01 Matrix · Independent: Pacific Atlantic, Word Ladder, Connected Components, Redundant Connection, Accounts Merge, Is Graph Bipartite, Graph Valid Tree · Stretch: Cheapest Flights Within K Stops, Min Cost to Connect All Points, Swim in Rising Water.

---

## Family 10: Backtracking (Week 6)
- **Triggers:** "return ALL subsets / combinations / permutations / valid placements", small `n <= 20`.
- **Invariant:** Explore a decision tree via `choose -> recurse -> unchoose`. Sort input and skip `nums[i] == nums[i-1]` at the *same tree level* (`i > start`) to avoid duplicate branches.
- **Template:**
```python
def subsets_with_dup(nums: list[int]) -> list[list[int]]:
    nums.sort()
    res, path = [], []
    def dfs(start: int):
        res.append(path[:])
        for i in range(start, len(nums)):
            if i > start and nums[i] == nums[i - 1]:
                continue
            path.append(nums[i])
            dfs(i + 1)
            path.pop()
    dfs(0)
    return res
```
- **Pitfalls:** Appending `path` instead of `path[:]` (aliasing bug); forgetting to undo `visited` / `path.pop()`.
- **Ladder:** Worked: Subsets II · Guided: Subsets, Combination Sum · Independent: Permutations, Letter Combinations, Word Search.

---

## Family 11: Dynamic Programming (Weeks 8–10)
- **Triggers:** "number of ways", "min/max cost or score", "can we reach/partition", overlapping subproblems + optimal substructure (Greedy fails on counterexamples).
- **Sub-patterns & Invariants:**
  1. *1-D:* `dp[i]` depends on `dp[i-1], dp[i-2]` (House Robber, Decode Ways).
  2. *0/1 Knapsack:* iterate items outer, capacity **backwards** inner (`for c in range(cap, w-1, -1)`).
  3. *Unbounded Knapsack:* iterate capacity **forwards** (items outer = combinations; capacity outer = permutations).
  4. *LIS:* `dp[i] = 1 + max(dp[j])` or `O(n log n)` patience sorting with `bisect_left`.
  5. *2-D Grid / String:* `dp[i][j]` for prefixes `s1[:i]` and `s2[:j]` (LCS, Edit Distance).
  6. *State-Machine:* track explicit finite states (`hold`, `sold`, `rest`).
- **Template (0/1 Knapsack — Subset Sum):**
```python
def can_partition(nums: list[int]) -> bool:
    total = sum(nums)
    if total % 2:
        return False
    target = total // 2
    dp = [False] * (target + 1)
    dp[0] = True
    for x in nums:
        for s in range(target, x - 1, -1):  # backwards = each item once
            dp[s] = dp[s] or dp[s - x]
    return dp[target]
```
- **Pitfalls:** Wrong loop direction in 0/1 vs Unbounded Knapsack; off-by-one in 1-indexed DP table for strings.
- **Ladder:**
  - *W8:* Climbing Stairs, Min Cost, House Robber I/II, Decode Ways, Coin Change I/II, Partition Equal Subset Sum, Target Sum, Max Product Subarray.
  - *W9:* LIS, Unique Paths, Min Path Sum, LCS, Edit Distance, Longest Palindromic Substring, Palindromic Substrings, Stock with Cooldown & Fee.
  - *W10:* Word Break, Interleaving String.

---

## Family 12: Greedy (Week 10)
- **Triggers:** "minimum jumps / can reach end", "circular tour", "partition labels", "maximize tasks/profit" where a local choice is provably safe via an **exchange argument**.
- **Invariant:** Prove (even informally) that replacing any optimal solution's first step with the greedy choice never makes it worse. If you find a counterexample (e.g., coins `[1, 3, 4]` for `6`), switch to DP.
- **Template (Jump Game II — BFS-like Greedy):**
```python
def jump(nums: list[int]) -> int:
    jumps = cur_end = farthest = 0
    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        if i == cur_end:
            jumps += 1
            cur_end = farthest
    return jumps
```
- **Ladder:** Worked: Jump Game II · Guided: Jump Game, Maximum Subarray · Independent: Gas Station, Hand of Straights, Partition Labels.

---

## Family 13: Bit Manipulation (Week 10)
- **Triggers:** "single unique number", "missing number in `O(1)` space", "power of 2", "count set bits", "small subset bitmask".
- **Core identities:** `x ^ x = 0`, `x ^ 0 = x`, `x & (x - 1)` clears lowest set bit, `x & -x` isolates lowest set bit.
- **Template (Count Set Bits — Brian Kernighan):**
```python
def hamming_weight(n: int) -> int:
    cnt = 0
    while n:
        n &= n - 1
        cnt += 1
    return cnt
```
- **Ladder:** Single Number, Number of 1 Bits, Counting Bits, Missing Number, Reverse Bits.

---

## Family 14: Design-a-Data-Structure (Weeks 5 & 11)
- **Triggers:** "design a class supporting `O(1)` / `O(log n)` operations" (cache, randomized set, timeline, snapshots).
- **Invariant:** Combine two complementary structures so each covers the other's weakness:
  - `HashMap + Doubly Linked List` -> `O(1)` lookup + `O(1)` recency reorder (LRU/LFU).
  - `HashMap + Dynamic Array` -> `O(1)` lookup + `O(1)` random index + swap-with-last `O(1)` delete.
  - `HashMap + Sorted List (bisect)` -> `O(log n)` versioned/time lookup.
- **Ladder:** Worked: LRU Cache · Guided: Time Based KV Store, Insert Delete GetRandom O(1) · Independent: Design Twitter, Snapshot Array, Design Browser History, Number of Recent Calls · Stretch: LFU Cache.
