# 2256. Minimum Average Difference

[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)](https://leetcode.com/problems/minimum-average-difference/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2026-12-08-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - Minimum Average Difference](https://leetcode.com/problems/minimum-average-difference/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

You are given a 
0-indexed
 integer array 
nums
 of length 
n
.


The 
average difference
 of the index 
i
 is the 
absolute
 
difference
 between the average of the 
first
 
i + 1
 elements of 
nums
 and the average of the 
last
 
n - i - 1
 elements. Both averages should be 
rounded down
 to the nearest integer.


Return
 the index with the 
minimum average difference
. If there are multiple such indices, return the 
smallest
 one.


Note:




The 
absolute difference
 of two numbers is the absolute value of their difference.


The 
average
 of 
n
 elements is the 
sum
 of the 
n
 elements divided (
integer division
) by 
n
.


The average of 
0
 elements is considered to be 
0
.




 


Example 1:




Input:
 nums = [2,5,3,9,5,3]

Output:
 3

Explanation:

- The average difference of index 0 is: |2 / 1 - (5 + 3 + 9 + 5 + 3) / 5| = |2 / 1 - 25 / 5| = |2 - 5| = 3.
- The average difference of index 1 is: |(2 + 5) / 2 - (3 + 9 + 5 + 3) / 4| = |7 / 2 - 20 / 4| = |3 - 5| = 2.
- The average difference of index 2 is: |(2 + 5 + 3) / 3 - (9 + 5 + 3) / 3| = |10 / 3 - 17 / 3| = |3 - 5| = 2.
- The average difference of index 3 is: |(2 + 5 + 3 + 9) / 4 - (5 + 3) / 2| = |19 / 4 - 8 / 2| = |4 - 4| = 0.
- The average difference of index 4 is: |(2 + 5 + 3 + 9 + 5) / 5 - 3 / 1| = |24 / 5 - 3 / 1| = |4 - 3| = 1.
- The average difference of index 5 is: |(2 + 5 + 3 + 9 + 5 + 3) / 6 - 0| = |27 / 6 - 0| = |4 - 0| = 4.
The average difference of index 3 is the minimum average difference so return 3.



Example 2:




Input:
 nums = [0]

Output:
 0

Explanation:

The only index is 0 so return 0.
The average difference of index 0 is: |0 / 1 - 0| = |0 - 0| = 0.



 


Constraints:




1 <= nums.length <= 10
5


0 <= nums[i] <= 10
5

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {

public int minimumAverageDifference(int[] nums) {
	int len = nums.length, res = 0;
	long min = Integer.MAX_VALUE, sum = 0, leftSum = 0, rightSum = 0;
	for (int num : nums)
		sum += num;
	for (int i = 0; i < len; i++) {
		leftSum += nums[i];
		rightSum = sum - leftSum;
		long diff = Math.abs(leftSum / (i + 1) - (len - i == 1 ? 0 : rightSum / (len -i - 1)));
		if (diff < min) {
			min = diff;
			res = i;
		}
	}
	return res;
}

}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
