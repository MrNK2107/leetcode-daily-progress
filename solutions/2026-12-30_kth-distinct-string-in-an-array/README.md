# 2053. Kth Distinct String in an Array

[![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)](https://leetcode.com/problems/kth-distinct-string-in-an-array/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2026-12-30-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - Kth Distinct String in an Array](https://leetcode.com/problems/kth-distinct-string-in-an-array/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

A 
distinct string
 is a string that is present only 
once
 in an array.


Given an array of strings 
arr
, and an integer 
k
, return 
the 
k
th
 
distinct string
 present in 
arr
. If there are 
fewer
 than 
k
 distinct strings, return 
an 
empty string 
""
.


Note that the strings are considered in the 
order in which they appear
 in the array.


 


Example 1:




Input:
 arr = ["d","b","c","b","c","a"], k = 2

Output:
 "a"

Explanation:

The only distinct strings in arr are "d" and "a".
"d" appears 1
st
, so it is the 1
st
 distinct string.
"a" appears 2
nd
, so it is the 2
nd
 distinct string.
Since k == 2, "a" is returned. 



Example 2:




Input:
 arr = ["aaa","aa","a"], k = 1

Output:
 "aaa"

Explanation:

All strings in arr are distinct, so the 1
st
 string "aaa" is returned.



Example 3:




Input:
 arr = ["a","b","a"], k = 3

Output:
 ""

Explanation:

The only distinct string is "b". Since there are fewer than 3 distinct strings, we return an empty string "".



 


Constraints:




1 <= k <= arr.length <= 1000


1 <= arr[i].length <= 5


arr[i]
 consists of lowercase English letters.

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {
    public String kthDistinct(String[] arr, int k) {

        HashMap<String, Boolean> map = new HashMap<>();
        int count = 0;
        for (int i = 0; i < arr.length; i++) {
            if (map.containsKey(arr[i])) {
                map.put(arr[i], false);

            } else {
                map.put(arr[i], true);
            }
        }

        for (String item : arr) {
            if (map.get(item) == true) {
                count++;
                if (count == k) {
                    return item;
                }
            }
        }
        return "";
    }
}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
