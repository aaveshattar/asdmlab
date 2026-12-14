# DSA: patterns, problems and self-check questions
 
Runs every weekday from week 1. Back to the [master plan](./00-master-plan.md).
 
Problem numbers are LeetCode numbers, written from memory. If a number does not match the title, search by title. Problems 252 and 253 need a premium account; the same problems exist free on other sites under the names "Meeting Rooms" and "Meeting Rooms II".
 
Target: about 190 problems by August, most of them solved twice.
 
## 1. Method
 
**The 30-minute protocol for every problem:**
 
1. **Minutes 0–5:** restate the problem, write two examples and one edge case, ask what the constraints imply.
2. **Minutes 5–10:** say the brute force and its complexity, then name the pattern.
3. **Minutes 10–25:** code it while talking.
4. **Minutes 25–30:** dry-run one example, state time and space complexity.
 
If you are stuck after 20 minutes, read the solution, close it, and re-code from memory the next day. Reading a solution without re-coding does not count as solved.
 
**Error log.** Keep one row per problem you failed or solved slowly:
 
| Date | Problem | Pattern | What I missed | Re-solve dates |
|---|---|---|---|---|
 
Re-solve on days 3, 7 and 21. Sunday's session comes from this log.
 
**Java habits that save time:**
 
- Use `ArrayDeque` for stacks and queues, not `Stack`.
- Use `int[26]` for lowercase letter counts.
- Use `map.merge(key, 1, Integer::sum)` for counting.
- Write `PriorityQueue` comparators with `Integer.compare`, not subtraction, to avoid overflow.
- Compute the midpoint as `lo + (hi - lo) / 2`.
- Use `StringBuilder` in loops.
 
## 2. Complexity questions you must answer instantly
 
1. What is the cost of `HashMap` get and put, on average and in the worst case?
2. Why is building a heap O(n), while n inserts cost O(n log n)?
3. What is the cost of sorting, and when does that make sorting the bottleneck?
4. What is the time and space cost of DFS and BFS on a graph with V vertices and E edges?
5. What is the recursion stack space for a balanced tree and for a skewed tree?
6. Why is a sliding window O(n) when it has a nested loop?
7. Given n up to 10^5, which complexities are acceptable? Given n up to 20?
 
## 3. Patterns
 
For each pattern: when to recognise it, the problems, and questions to answer aloud after solving them.
 
### Arrays and hashing (weeks 1–3)
 
**Recognise:** "find a pair", "count", "seen before", "subarray sum", "group by".
 
| # | Title |
|---|---|
| 1 | Two Sum |
| 26 | Remove Duplicates from Sorted Array |
| 121 | Best Time to Buy and Sell Stock |
| 217 | Contains Duplicate |
| 238 | Product of Array Except Self |
| 53 | Maximum Subarray |
| 189 | Rotate Array |
| 88 | Merge Sorted Array |
| 122 | Best Time to Buy and Sell Stock II |
| 283 | Move Zeroes |
| 560 | Subarray Sum Equals K |
| 128 | Longest Consecutive Sequence |
| 242 | Valid Anagram |
| 49 | Group Anagrams |
| 387 | First Unique Character in a String |
| 383 | Ransom Note |
| 347 | Top K Frequent Elements |
 
**Self-check:**
 
1. Why does 560 need a prefix-sum map and not a sliding window?
2. What is Kadane's invariant in 53?
3. How does 238 avoid division?
4. Why is 128 O(n) even though it has a nested loop?
5. Solve 347 three ways: sort, heap, bucket. Give the complexity of each.
 
### Two pointers (week 4)
 
**Recognise:** sorted input, pairs or triplets, in-place rearrangement, palindromes.
 
| # | Title |
|---|---|
| 125 | Valid Palindrome |
| 167 | Two Sum II |
| 11 | Container With Most Water |
| 15 | 3Sum |
| 80 | Remove Duplicates from Sorted Array II |
| 42 | Trapping Rain Water |
| 18 | 4Sum (week 5) |
 
**Self-check:**
 
1. In 11, why is it safe to move the shorter side?
2. How do you skip duplicates in 15 without a set?
3. Solve 42 with prefix arrays, then with two pointers. Why does the two-pointer version work?
 
### Sliding window (week 5)
 
**Recognise:** "longest" or "shortest" contiguous substring or subarray under a condition.
 
| # | Title |
|---|---|
| 3 | Longest Substring Without Repeating Characters (week 3) |
| 424 | Longest Repeating Character Replacement |
| 567 | Permutation in String |
| 76 | Minimum Window Substring |
| 239 | Sliding Window Maximum |
 
**Self-check:**
 
1. State the window invariant for each problem.
2. When do you shrink with `while`, and when with `if`?
3. Why does 239 need a deque and not a heap?
4. Which problems are fixed-size windows and which are variable?
 
### Stack and monotonic stack (week 6)
 
**Recognise:** matching pairs, "next greater", "previous smaller", undo, expression evaluation.
 
| # | Title |
|---|---|
| 20 | Valid Parentheses |
| 155 | Min Stack |
| 150 | Evaluate Reverse Polish Notation |
| 739 | Daily Temperatures |
| 496 | Next Greater Element I |
| 735 | Asteroid Collision |
| 84 | Largest Rectangle in Histogram |
 
**Self-check:**
 
1. Why store indices and not values in 739?
2. What does the stack hold at every moment in 84?
3. How does 155 return the minimum in O(1)?
 
### Binary search (week 7)
 
**Recognise:** sorted data, or "minimum value such that a condition holds" where the condition is monotonic.
 
| # | Title |
|---|---|
| 704 | Binary Search |
| 33 | Search in Rotated Sorted Array |
| 153 | Find Minimum in Rotated Sorted Array |
| 34 | Find First and Last Position of Element |
| 74 | Search a 2D Matrix |
| 875 | Koko Eating Bananas |
| 1011 | Capacity to Ship Packages Within D Days |
 
**Self-check:**
 
1. Write the lower-bound template from memory. What are the loop condition and the two updates?
2. In 33, how do you decide which half is sorted?
3. In 875 and 1011, what is the search space and what is the monotonic predicate?
 
### Linked list (week 8)
 
**Recognise:** pointer rewiring, slow and fast pointers, dummy head.
 
| # | Title |
|---|---|
| 206 | Reverse Linked List |
| 21 | Merge Two Sorted Lists |
| 141 | Linked List Cycle |
| 142 | Linked List Cycle II |
| 19 | Remove Nth Node From End of List |
| 2 | Add Two Numbers |
| 138 | Copy List with Random Pointer |
| 25 | Reverse Nodes in k-Group (Phase 6) |
 
**Self-check:**
 
1. Reverse a list iteratively and recursively.
2. Why does the cycle start lie where the two pointers meet in 142?
3. When does a dummy head remove edge cases?
 
### Trees (weeks 9–10)
 
**Recognise:** recursion that returns something from each subtree; level order means BFS.
 
| # | Title |
|---|---|
| 226 | Invert Binary Tree |
| 104 | Maximum Depth of Binary Tree |
| 543 | Diameter of Binary Tree |
| 110 | Balanced Binary Tree |
| 100 | Same Tree |
| 572 | Subtree of Another Tree |
| 102 | Binary Tree Level Order Traversal |
| 199 | Binary Tree Right Side View |
| 103 | Binary Tree Zigzag Level Order Traversal |
| 98 | Validate Binary Search Tree |
| 230 | Kth Smallest Element in a BST |
| 235 | Lowest Common Ancestor of a BST |
| 236 | Lowest Common Ancestor of a Binary Tree |
| 105 | Construct Binary Tree from Preorder and Inorder |
| 297 | Serialize and Deserialize Binary Tree (Phase 6) |
| 124 | Binary Tree Maximum Path Sum (Phase 6) |
 
**Self-check:**
 
1. In 543 and 124, what does the function return, and what does it update on the side?
2. Why does checking only a node's children fail in 98?
3. Write inorder traversal iteratively.
4. Explain 236 in three sentences.
 
### Graphs (week 11)
 
**Recognise:** grids, dependencies, connectivity, shortest path.
 
| # | Title |
|---|---|
| 200 | Number of Islands |
| 133 | Clone Graph |
| 994 | Rotting Oranges |
| 207 | Course Schedule |
| 210 | Course Schedule II |
| 417 | Pacific Atlantic Water Flow |
| 684 | Redundant Connection |
| 127 | Word Ladder (Phase 6) |
| 743 | Network Delay Time (Phase 6) |
 
**Self-check:**
 
1. When is BFS required and not DFS?
2. Why is 994 a multi-source BFS?
3. Detect a cycle in a directed graph two ways: in-degree and three-colour DFS.
4. Write union-find with path compression from memory.
5. When does Dijkstra fail?
 
### Heaps (week 12)
 
**Recognise:** "top k", "kth largest", merging sorted streams, running median.
 
| # | Title |
|---|---|
| 215 | Kth Largest Element in an Array |
| 347 | Top K Frequent Elements (heap version) |
| 973 | K Closest Points to Origin |
| 23 | Merge k Sorted Lists |
| 295 | Find Median from Data Stream |
 
**Self-check:**
 
1. For "k largest", do you use a min-heap or a max-heap, and why does its size stay k?
2. What is the complexity of 23 with a heap?
3. How do the two heaps in 295 stay balanced?
 
### Intervals (week 13)
 
| # | Title |
|---|---|
| 56 | Merge Intervals |
| 57 | Insert Interval |
| 252 | Meeting Rooms |
| 253 | Meeting Rooms II |
| 435 | Non-overlapping Intervals |
 
**Self-check:**
 
1. When do you sort by start, and when by end?
2. Solve 253 with a heap, then with a sweep line.
 
### Greedy (week 14)
 
| # | Title |
|---|---|
| 55 | Jump Game |
| 45 | Jump Game II |
| 134 | Gas Station |
| 763 | Partition Labels |
| 621 | Task Scheduler |
 
**Self-check:**
 
1. For each problem, state the greedy choice and why it is safe.
2. How do you tell a greedy problem from a DP problem?
 
### Backtracking (week 15)
 
| # | Title |
|---|---|
| 78 | Subsets |
| 46 | Permutations |
| 39 | Combination Sum |
| 22 | Generate Parentheses |
| 17 | Letter Combinations of a Phone Number |
| 79 | Word Search |
 
**Self-check:**
 
1. Write the choose, explore, un-choose template.
2. What is the size of the output for subsets and for permutations?
3. Where do you prune in 22 and 39?
 
### Dynamic programming (weeks 17–19)
 
**Recognise:** "number of ways", "minimum cost", "can you reach", with overlapping subproblems.
 
| # | Title |
|---|---|
| 70 | Climbing Stairs |
| 198 | House Robber |
| 213 | House Robber II |
| 322 | Coin Change |
| 518 | Coin Change II |
| 300 | Longest Increasing Subsequence |
| 1143 | Longest Common Subsequence |
| 62 | Unique Paths |
| 139 | Word Break |
| 416 | Partition Equal Subset Sum |
| 152 | Maximum Product Subarray |
| 91 | Decode Ways |
| 72 | Edit Distance (Phase 6) |
 
**Self-check.** For every DP problem, write these four lines before coding:
 
1. What does `dp[i]` (or `dp[i][j]`) mean?
2. What is the recurrence?
3. What are the base cases?
4. In what order are states filled, and can space be reduced?
 
Then: why does the loop order differ between 322 and 518?
 
### Design problems (week 20)
 
| # | Title |
|---|---|
| 146 | LRU Cache |
| 208 | Implement Trie |
| 380 | Insert Delete GetRandom O(1) |
| 981 | Time Based Key-Value Store |
| 341 | Flatten Nested List Iterator |
| 460 | LFU Cache (Phase 6) |
 
**Self-check:**
 
1. Why does 146 need a hash map and a doubly linked list together?
2. Code 146 without `LinkedHashMap` in 20 minutes.
3. How does 380 delete in O(1)?
 
## 4. Timed practice (Phase 5 onward)
 
- Pick an unseen medium from a company-tagged list. Set a 30-minute timer.
- Talk aloud the whole time, or record yourself.
- Score yourself on four things: correct, optimal, explained clearly, finished in time.
- Any score below three out of four goes in the error log.
 
Readiness signal: you pass 7 of 10 unseen mediums at three out of four or better.