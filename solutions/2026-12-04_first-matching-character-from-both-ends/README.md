# 3884. First Matching Character From Both Ends

[![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)](https://leetcode.com/problems/first-matching-character-from-both-ends/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2026-12-04-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - First Matching Character From Both Ends](https://leetcode.com/problems/first-matching-character-from-both-ends/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

You are given a string 
s
 of length 
n
 consisting of lowercase English letters.


Return the smallest index 
i
 such that 
s[i] == s[n - i - 1]
.


If no such index exists, return -1.


 


Example 1:




Input:
 
s = "abcacbd"


Output:
 
1


Explanation:


At index 
i = 1
, 
s[1]
 and 
s[5]
 are both 
'b'
.


No smaller index satisfies the condition, so the answer is 1.




Example 2:




Input:
 
s = "abc"


Output:
 
1


Explanation:


​​​​​​​At index 
i = 1
, the two compared positions coincide, so both characters are 
'b'
.


No smaller index satisfies the condition, so the answer is 1.




Example 3:




Input:
 
s = "abcdab"


Output:
 
-1


Explanation:


​​​​​​​For every index 
i
, the characters at positions 
i
 and 
n - i - 1
 are different.


Therefore, no valid index exists, so the answer is -1.




 


Constraints:




1 <= n == s.length <= 100


s
 consists of lowercase English letters.

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {
    public int firstMatchingIndex(String s) {
        int n=s.length();
        for(int i=0;i<n;i++) if(s.charAt(i)==s.charAt(n-1-i)) return i;
        return -1;
    }
}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
