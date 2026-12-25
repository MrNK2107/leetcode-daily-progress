# 672. Bulb Switcher II

[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)](https://leetcode.com/problems/bulb-switcher-ii/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2026-12-25-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - Bulb Switcher II](https://leetcode.com/problems/bulb-switcher-ii/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

There is a room with 
n
 bulbs labeled from 
1
 to 
n
 that all are turned on initially, and 
four buttons
 on the wall. Each of the four buttons has a different functionality where:




Button 1:
 Flips the status of all the bulbs.


Button 2:
 Flips the status of all the bulbs with even labels (i.e., 
2, 4, ...
).


Button 3:
 Flips the status of all the bulbs with odd labels (i.e., 
1, 3, ...
).


Button 4:
 Flips the status of all the bulbs with a label 
j = 3k + 1
 where 
k = 0, 1, 2, ...
 (i.e., 
1, 4, 7, 10, ...
).




You must make 
exactly
 
presses
 button presses in total. For each press, you may pick 
any
 of the four buttons to press.


Given the two integers 
n
 and 
presses
, return 
the number of 
different possible statuses
 after performing all 
presses
 button presses
.


 


Example 1:




Input:
 n = 1, presses = 1

Output:
 2

Explanation:
 Status can be:
- [off] by pressing button 1
- [on] by pressing button 2



Example 2:




Input:
 n = 2, presses = 1

Output:
 3

Explanation:
 Status can be:
- [off, off] by pressing button 1
- [on, off] by pressing button 2
- [off, on] by pressing button 3



Example 3:




Input:
 n = 3, presses = 1

Output:
 4

Explanation:
 Status can be:
- [off, off, off] by pressing button 1
- [on, off, on] by pressing button 2
- [off, on, off] by pressing button 3
- [off, on, on] by pressing button 4



 


Constraints:




1 <= n <= 1000


0 <= presses <= 1000

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {
    public int flipLights(int n, int presses) {
        n = Math.min(n, 3);
        if(presses == 0){
            return 1;
        }if(presses == 1){
            return new int[]{2, 3, 4}[n - 1];
        }if(presses == 2){
            return new int[]{2, 4, 7}[n - 1];
        }
        return (int)Math.pow(2, n);
    }
}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
