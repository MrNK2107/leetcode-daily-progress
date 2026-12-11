# 3983. Subsequence After One Replacement

[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)](https://leetcode.com/problems/subsequence-after-one-replacement/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2026-12-11-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - Subsequence After One Replacement](https://leetcode.com/problems/subsequence-after-one-replacement/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

You are given two strings 
s
 and 
t
 consisting of lowercase English letters.


You may choose 
at most
 one index in 
s
 and replace the character at that index with any lowercase English letter.


Return 
true
 if it is possible to make 
s
 a 
subsequence
 of 
t
; otherwise, return 
false
.


 


Example 1:




Input:
 
s = "cat", t = "chat"


Output:
 
true


Explanation:




Replace 
s[1]
 from 
'a'
 to 
'h'
. The resulting string is 
"cht"
.


"cht"
 is a subsequence of 
"chat"
 because we can match 
'c'
, 
'h'
, and 
't'
 in order.






Example 2:




Input:
 
s = "plane", t = "apple"


Output:
 
false


Explanation:




The characters 
'p'
, 
'l'
, and 
'e'
 can be matched in 
t
, but the remaining characters cannot be matched while preserving the required order.


Even after replacing any one character in 
s
, it is impossible to make 
s
 a subsequence of 
t
.






 


Constraints:




1 <= s.length, t.length <= 10
5


s
 and 
t
 consist only of lowercase English letters.

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {
    public boolean canMakeSubsequence(String s, String t) {
        int m = s.length(), n = t.length();
        int i0 = 0, i1 = 0, j = 0;

        while (i1 < m && j < n) {
            if (s.charAt(i1) == t.charAt(j)) {
                i1++;
            }

            i1 = Math.max(i1, i0 + 1);

            if (s.charAt(i0) == t.charAt(j)) {
                i0++;
            }

            j++;
        }

        return i1 == m;
    }
}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
