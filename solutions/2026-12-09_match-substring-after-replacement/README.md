# 2301. Match Substring After Replacement

[![Difficulty](https://img.shields.io/badge/Difficulty-Hard-red?style=for-the-badge)](https://leetcode.com/problems/match-substring-after-replacement/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2026-12-09-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - Match Substring After Replacement](https://leetcode.com/problems/match-substring-after-replacement/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

You are given two strings 
s
 and 
sub
. You are also given a 2D character array 
mappings
 where 
mappings[i] = [old
i
, new
i
]
 indicates that you may perform the following operation 
any
 number of times:




Replace
 a character 
old
i
 of 
sub
 with 
new
i
.




Each character in 
sub
 
cannot
 be replaced more than once.


Return 
true
 if it is possible to make 
sub
 a substring of 
s
 by replacing zero or more characters according to 
mappings
. Otherwise, return 
false
.


A 
substring
 is a contiguous non-empty sequence of characters within a string.


 


Example 1:




Input:
 s = "fool3e7bar", sub = "leet", mappings = [["e","3"],["t","7"],["t","8"]]

Output:
 true

Explanation:
 Replace the first 'e' in sub with '3' and 't' in sub with '7'.
Now sub = "l3e7" is a substring of s, so we return true.


Example 2:




Input:
 s = "fooleetbar", sub = "f00l", mappings = [["o","0"]]

Output:
 false

Explanation:
 The string "f00l" is not a substring of s and no replacements can be made.
Note that we cannot replace '0' with 'o'.



Example 3:




Input:
 s = "Fool33tbaR", sub = "leetd", mappings = [["e","3"],["t","7"],["t","8"],["d","b"],["p","b"]]

Output:
 true

Explanation:
 Replace the first and second 'e' in sub with '3' and 'd' in sub with 'b'.
Now sub = "l33tb" is a substring of s, so we return true.




 


Constraints:




1 <= sub.length <= s.length <= 5000


0 <= mappings.length <= 1000


mappings[i].length == 2


old
i
 != new
i


s
 and 
sub
 consist of uppercase and lowercase English letters and digits.


old
i
 and 
new
i
 are either uppercase or lowercase English letters or digits.

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {
    public boolean matchReplacement(String s, String sub, char[][] mappings) {
        int m = sub.length(), n = s.length();
        final int RANGE = 'z' - '0' + 1;
        
        boolean[][] multiMap = new boolean[RANGE][RANGE];
        for (char[] map : mappings) {
            char from = map[0], to = map[1];
            multiMap[from - '0'][to - '0'] = true;
        }
        // Now, we use a naive string matching algorithm
        // This will run in O(mn) time.
        for (int i = 0; i < n - m + 1; i++) {
            int j = 0;
            while (j < m) {
                char sc = s.charAt(i + j), subc = sub.charAt(j);
                if (sc != subc && !multiMap[subc - '0'][sc - '0'])
                    break;
                j++;
            }
            // Went the whole length of substring, return true:
            if (j == m)
                return true;
        }
        return false;
    }
}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
