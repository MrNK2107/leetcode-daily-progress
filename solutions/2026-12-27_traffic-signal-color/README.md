# 3894. Traffic Signal Color

[![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)](https://leetcode.com/problems/traffic-signal-color/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2026-12-27-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - Traffic Signal Color](https://leetcode.com/problems/traffic-signal-color/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

You are given an integer 
timer
 representing the remaining time (in seconds) on a traffic signal.


The signal follows these rules:




If 
timer == 0
, the signal is 
"Green"


If 
timer == 30
, the signal is 
"Orange"


If 
30 < timer <= 90
, the signal is 
"Red"




Return the current state of the signal. If none of the above conditions are met, return 
"Invalid"
.


 


Example 1:




Input:
 
timer = 60


Output:
 
"Red"


Explanation:


Since 
timer = 60
, and 
30 < timer <= 90
, the answer is 
"Red"
.




Example 2:




Input:
 
timer = 5


Output:
 
"Invalid"


Explanation:


Since 
timer = 5
, it does not satisfy any of the given conditions, the answer is 
"Invalid"
.




 


Constraints:




0 <= timer <= 1000

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {
    public String trafficSignal(int timer) {
        if(timer==0) return "Green";
        if(timer==30) return "Orange";
        if(timer>30&&timer<=90) return "Red";
        return "Invalid";
    }
}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
