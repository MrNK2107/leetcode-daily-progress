# 3561. Resulting String After Adjacent Removals

[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)](https://leetcode.com/problems/resulting-string-after-adjacent-removals/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2026-12-05-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - Resulting String After Adjacent Removals](https://leetcode.com/problems/resulting-string-after-adjacent-removals/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

You are given a string 
s
 consisting of lowercase English letters.


You 
must
 repeatedly perform the following operation while the string 
s
 has 
at least
 two 
consecutive 
characters:




Remove the 
leftmost
 pair of 
adjacent
 characters in the string that are 
consecutive
 in the alphabet, in either order (e.g., 
'a'
 and 
'b'
, or 
'b'
 and 
'a'
).


Shift the remaining characters to the left to fill the gap.




Return the resulting string after no more operations can be performed.


Note:
 Consider the alphabet as circular, thus 
'a'
 and 
'z'
 are consecutive.


 


Example 1:




Input:
 
s = "abc"


Output:
 
"c"


Explanation:




Remove 
"ab"
 from the string, leaving 
"c"
 as the remaining string.


No further operations are possible. Thus, the resulting string after all possible removals is 
"c"
.






Example 2:




Input:
 
s = "adcb"


Output:
 
""


Explanation:




Remove 
"dc"
 from the string, leaving 
"ab"
 as the remaining string.


Remove 
"ab"
 from the string, leaving 
""
 as the remaining string.


No further operations are possible. Thus, the resulting string after all possible removals is 
""
.






Example 3:




Input:
 
s = "zadb"


Output:
 
"db"


Explanation:




Remove 
"za"
 from the string, leaving 
"db"
 as the remaining string.


No further operations are possible. Thus, the resulting string after all possible removals is 
"db"
.






 


Constraints:




1 <= s.length <= 10
5


s
 consists only of lowercase English letters.

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {
    public String resultingString(String s) {
        StringBuilder stk = new StringBuilder();
        for (char c : s.toCharArray()) {
            if (stk.length() > 0 && isContiguous(stk.charAt(stk.length() - 1), c)) {
                stk.deleteCharAt(stk.length() - 1);
            } else {
                stk.append(c);
            }
        }
        return stk.toString();
    }

    private boolean isContiguous(char a, char b) {
        int t = Math.abs(a - b);
        return t == 1 || t == 25;
    }
}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
