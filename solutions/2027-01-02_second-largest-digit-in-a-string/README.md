# 1796. Second Largest Digit in a String

[![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)](https://leetcode.com/problems/second-largest-digit-in-a-string/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2027-01-02-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - Second Largest Digit in a String](https://leetcode.com/problems/second-largest-digit-in-a-string/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

Given an alphanumeric string 
s
, return 
the 
second largest
 numerical digit that appears in 
s
, or 
-1
 if it does not exist
.


An 
alphanumeric
 
string is a string consisting of lowercase English letters and digits.


 


Example 1:




Input:
 s = "dfa12321afd"

Output:
 2

Explanation:
 The digits that appear in s are [1, 2, 3]. The second largest digit is 2.



Example 2:




Input:
 s = "abc1111"

Output:
 -1

Explanation:
 The digits that appear in s are [1]. There is no second largest digit. 



 


Constraints:




1 <= s.length <= 500


s
 consists of only lowercase English letters and digits.

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {
    public int secondHighest(String s) {
        int[] arr = new int[10];
        for(int i = 0;i<s.length();i++){
            if(s.charAt(i) - '0' <=9 & s.charAt(i)-'0' >=0){
                arr[s.charAt(i)-'0']++;
            }
        }
        boolean first = false;
        for(int i = 9;i>=0;i--){
            if(arr[i] !=0){
                if(first)
                    return i;
                else first = true;
            }
        }
        
        
        return -1;
    }
}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
