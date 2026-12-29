# 3530. Maximum Profit from Valid Topological Order in DAG

[![Difficulty](https://img.shields.io/badge/Difficulty-Hard-red?style=for-the-badge)](https://leetcode.com/problems/maximum-profit-from-valid-topological-order-in-dag/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2026-12-29-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - Maximum Profit from Valid Topological Order in DAG](https://leetcode.com/problems/maximum-profit-from-valid-topological-order-in-dag/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

You are given a 
Directed Acyclic Graph (DAG)
 with 
n
 nodes labeled from 
0
 to 
n - 1
, represented by a 2D array 
edges
, where 
edges[i] = [u
i
, v
i
]
 indicates a directed edge from node 
u
i
 to 
v
i
. Each node has an associated 
score
 given in an array 
score
, where 
score[i]
 represents the score of node 
i
.


You must process the nodes in a 
valid topological order
. Each node is assigned a 
1-based position
 in the processing order.


The 
profit
 is calculated by summing up the product of each node's score and its position in the ordering.


Return the 
maximum 
possible profit achievable with an optimal topological order.


A 
topological order
 of a DAG is a linear ordering of its nodes such that for every directed edge 
u → v
, node 
u
 comes before 
v
 in the ordering.


 


Example 1:




Input:
 
n = 2, edges = [[0,1]], score = [2,3]


Output:
 
8


Explanation:




Node 1 depends on node 0, so a valid order is 
[0, 1]
.








Node


Processing Order


Score


Multiplier


Profit Calculation










0


1st


2


1


2 × 1 = 2






1


2nd


3


2


3 × 2 = 6








The maximum total profit achievable over all valid topological orders is 
2 + 6 = 8
.




Example 2:




Input:
 
n = 3, edges = [[0,1],[0,2]], score = [1,6,3]


Output:
 
25


Explanation:




Nodes 1 and 2 depend on node 0, so the most optimal valid order is 
[0, 2, 1]
.








Node


Processing Order


Score


Multiplier


Profit Calculation










0


1st


1


1


1 × 1 = 1






2


2nd


3


2


3 × 2 = 6






1


3rd


6


3


6 × 3 = 18








The maximum total profit achievable over all valid topological orders is 
1 + 6 + 18 = 25
.




 


Constraints:




1 <= n == score.length <= 22


1 <= score[i] <= 10
5


0 <= edges.length <= n * (n - 1) / 2


edges[i] == [u
i
, v
i
]
 denotes a directed edge from 
u
i
 to 
v
i
.


0 <= u
i
, v
i
 < n


u
i
 != v
i


The input graph is 
guaranteed
 to be a 
DAG
.


There are no duplicate edges.

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {
  public int maxProfit(int n, int[][] edges, int[] score) {
    final int maxMask = 1 << n;
    // need[i] := the bitmask representing all nodes that must be placed before node i
    int[] need = new int[n];
    // dp[mask] := the maximum profit achievable by placing the set of nodes represented by `mask`
    int[] dp = new int[maxMask];
    Arrays.fill(dp, -1);
    dp[0] = 0;

    for (int[] edge : edges) {
      final int u = edge[0];
      final int v = edge[1];
      need[v] |= 1 << u;
    }

    // Iterate over all subsets of nodes (represented by bitmask `mask`)
    for (int mask = 0; mask < maxMask; ++mask) {
      if (dp[mask] == -1)
        continue;
      // Determine the position of the next node to be placed (1-based).
      int pos = Integer.bitCount(mask) + 1;
      // Try to place each node `i` that hasn't been placed yet.
      for (int i = 0; i < n; ++i) {
        if ((mask >> i & 1) == 1)
          continue;
        // Check if all dependencies of node `i` are already placed.
        if ((mask & need[i]) == need[i]) {
          final int newMask = mask | 1 << i; // Mark node `i` as placed.
          dp[newMask] = Math.max(dp[newMask], dp[mask] + score[i] * pos);
        }
      }
    }

    return dp[maxMask - 1];
  }
}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
