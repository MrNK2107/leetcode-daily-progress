# 319. Bulb Switcher

[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)](https://leetcode.com/problems/bulb-switcher/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2026-12-24-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - Bulb Switcher](https://leetcode.com/problems/bulb-switcher/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

There are 
n
 bulbs that are initially off. You first turn on all the bulbs, then you turn off every second bulb.


On the third round, you toggle every third bulb (turning on if it's off or turning off if it's on). For the 
i
th
 round, you toggle every 
i
 bulb. For the 
n
th
 round, you only toggle the last bulb.


Return 
the number of bulbs that are on after 
n
 rounds
.


 


Example 1:






Input:
 n = 3

Output:
 1

Explanation:
 At first, the three bulbs are [off, off, off].
After the first round, the three bulbs are [on, on, on].
After the second round, the three bulbs are [on, off, on].
After the third round, the three bulbs are [on, off, off]. 
So you should return 1 because there is only one bulb is on.


Example 2:




Input:
 n = 0

Output:
 0



Example 3:




Input:
 n = 1

Output:
 1



 


Constraints:




0 <= n <= 10
9

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {
    public int bulbSwitch(int n) {
        return (int)Math.sqrt(n);
    }
}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
