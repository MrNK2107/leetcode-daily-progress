# 1201. Ugly Number III

[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)](https://leetcode.com/problems/ugly-number-iii/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2026-12-01-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - Ugly Number III](https://leetcode.com/problems/ugly-number-iii/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

An 
ugly number
 is a positive integer that is divisible by 
a
, 
b
, or 
c
.


Given four integers 
n
, 
a
, 
b
, and 
c
, return the 
n
th
 
ugly number
.


 


Example 1:




Input:
 n = 3, a = 2, b = 3, c = 5

Output:
 4

Explanation:
 The ugly numbers are 2, 3, 4, 5, 6, 8, 9, 10... The 3
rd
 is 4.



Example 2:




Input:
 n = 4, a = 2, b = 3, c = 4

Output:
 6

Explanation:
 The ugly numbers are 2, 3, 4, 6, 8, 9, 10, 12... The 4
th
 is 6.



Example 3:




Input:
 n = 5, a = 2, b = 11, c = 13

Output:
 10

Explanation:
 The ugly numbers are 2, 4, 6, 8, 10, 11, 12, 13... The 5
th
 is 10.



 


Constraints:




1 <= n, a, b, c <= 10
9


1 <= a * b * c <= 10
18


It is guaranteed that the result will be in range 
[1, 2 * 10
9
]
.

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {
    public int nthUglyNumber(int n, int a, int b, int c) {
        long ab = lcm(a, b);
        long bc = lcm(b, c);
        long ac = lcm(a, c);
        long abc = lcm(ab, c);
        long l = 1, r = 2000000000;
        while (l < r) {
            long mid = (l + r) >> 1;
            if (mid / a + mid / b + mid / c - mid / ab - mid / bc - mid / ac + mid / abc >= n) {
                r = mid;
            } else {
                l = mid + 1;
            }
        }
        return (int) l;
    }

    private long gcd(long a, long b) {
        return b == 0 ? a : gcd(b, a % b);
    }

    private long lcm(long a, long b) {
        return a * b / gcd(a, b);
    }
}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
