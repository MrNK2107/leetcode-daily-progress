# 1202. Smallest String With Swaps

[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)](https://leetcode.com/problems/smallest-string-with-swaps/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2026-12-02-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - Smallest String With Swaps](https://leetcode.com/problems/smallest-string-with-swaps/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

You are given a string 
s
, and an array of pairs of indices in the string 
pairs
 where 
pairs[i] = [a, b]
 indicates 2 indices(0-indexed) of the string.


You can swap the characters at any pair of indices in the given 
pairs
 
any number of times
.


Return the lexicographically smallest string that 
s
 can be changed to after using the swaps.


 


Example 1:




Input:
 s = "dcab", pairs = [[0,3],[1,2]]

Output:
 "bacd"

Explaination:
 
Swap s[0] and s[3], s = "bcad"
Swap s[1] and s[2], s = "bacd"



Example 2:




Input:
 s = "dcab", pairs = [[0,3],[1,2],[0,2]]

Output:
 "abcd"

Explaination: 

Swap s[0] and s[3], s = "bcad"
Swap s[0] and s[2], s = "acbd"
Swap s[1] and s[2], s = "abcd"


Example 3:




Input:
 s = "cba", pairs = [[0,1],[1,2]]

Output:
 "abc"

Explaination: 

Swap s[0] and s[1], s = "bca"
Swap s[1] and s[2], s = "bac"
Swap s[0] and s[1], s = "abc"



 


Constraints:




1 <= s.length <= 10^5


0 <= pairs.length <= 10^5


0 <= pairs[i][0], pairs[i][1] < s.length


s
 only contains lower case English letters.

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {
    int[] parent;
    int[] level;
    public String smallestStringWithSwaps(String s, List<List<Integer>> pairs) {
        char[] cs = s.toCharArray();
        parent = new int[cs.length];
        level = new int[cs.length];
        HashMap<Integer, PriorityQueue<Character>> map = new HashMap<>();
        for (int i = 0; i < parent.length; i++)
            parent[i] = i;
        for (List<Integer> pair : pairs) 
            union(pair.get(0), pair.get(1));
        for (int i = 0; i < cs.length; i++) {
            int p = find(i);
            PriorityQueue<Character> pq = map.getOrDefault(p, new PriorityQueue<Character>());
            pq.offer(cs[i]);
            map.putIfAbsent(p, pq);
        }
        for (int i = 0; i < cs.length; i++) 
            cs[i] = map.get(find(i)).poll();
        return new String(cs);
    }
    
    private void union(int a, int b) {
        int pa = find(a);
        int pb = find(b);
        if (pa != pb) {
            if (level[pa] > level[pb])
                parent[pb] = pa;
            else if (level[pb] > level[pa])
                parent[pa] = pb;
            else {
                parent[pb] = pa;
                level[pa]++;
            }
        }
    }
    
    private int find(int a) {
        if (parent[a] == a)
            return a;
        parent[a] = find(parent[a]);
        return parent[a];
    }
}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
