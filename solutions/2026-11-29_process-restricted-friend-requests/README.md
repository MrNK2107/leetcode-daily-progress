# 2076. Process Restricted Friend Requests

[![Difficulty](https://img.shields.io/badge/Difficulty-Hard-red?style=for-the-badge)](https://leetcode.com/problems/process-restricted-friend-requests/)
[![Language](https://img.shields.io/badge/Language-Java_21-orange?style=for-the-badge&logo=openjdk)](Solution.java)
[![Date](https://img.shields.io/badge/Solved-2026-11-29-blue?style=for-the-badge)](README.md)
[![Verdict](https://img.shields.io/badge/Verdict-ready_for_submission-brightgreen?style=for-the-badge)](README.md)

- **Problem Link:** [LeetCode - Process Restricted Friend Requests](https://leetcode.com/problems/process-restricted-friend-requests/)
- **Runtime:** `N/A`
- **Memory:** `N/A`

---

## 📝 Problem Statement

You are given an integer 
n
 indicating the number of people in a network. Each person is labeled from 
0
 to 
n - 1
.


You are also given a 
0-indexed
 2D integer array 
restrictions
, where 
restrictions[i] = [x
i
, y
i
]
 means that person 
x
i
 and person 
y
i
 
cannot 
become 
friends
,
 
either 
directly
 or 
indirectly
 through other people.


Initially, no one is friends with each other. You are given a list of friend requests as a 
0-indexed
 2D integer array 
requests
, where 
requests[j] = [u
j
, v
j
]
 is a friend request between person 
u
j
 and person 
v
j
.


A friend request is 
successful 
if 
u
j
 and 
v
j
 can be 
friends
. Each friend request is processed in the given order (i.e., 
requests[j]
 occurs before 
requests[j + 1]
), and upon a successful request, 
u
j
 and 
v
j
 
become direct friends
 for all future friend requests.


Return 
a 
boolean array
 
result
,
 where each 
result[j]
 is 
true
 if the 
j
th
 friend request is 
successful
 or 
false
 if it is not
.


Note:
 If 
u
j
 and 
v
j
 are already direct friends, the request is still 
successful
.


 


Example 1:




Input:
 n = 3, restrictions = [[0,1]], requests = [[0,2],[2,1]]

Output:
 [true,false]

Explanation:

Request 0: Person 0 and person 2 can be friends, so they become direct friends. 
Request 1: Person 2 and person 1 cannot be friends since person 0 and person 1 would be indirect friends (1--2--0).



Example 2:




Input:
 n = 3, restrictions = [[0,1]], requests = [[1,2],[0,2]]

Output:
 [true,false]

Explanation:

Request 0: Person 1 and person 2 can be friends, so they become direct friends.
Request 1: Person 0 and person 2 cannot be friends since person 0 and person 1 would be indirect friends (0--2--1).



Example 3:




Input:
 n = 5, restrictions = [[0,1],[1,2],[2,3]], requests = [[0,4],[1,2],[3,1],[3,4]]

Output:
 [true,false,true,false]

Explanation:

Request 0: Person 0 and person 4 can be friends, so they become direct friends.
Request 1: Person 1 and person 2 cannot be friends since they are directly restricted.
Request 2: Person 3 and person 1 can be friends, so they become direct friends.
Request 3: Person 3 and person 4 cannot be friends since person 0 and person 1 would be indirect friends (0--4--3--1).



 


Constraints:




2 <= n <= 1000


0 <= restrictions.length <= 1000


restrictions[i].length == 2


0 <= x
i
, y
i
 <= n - 1


x
i
 != y
i


1 <= requests.length <= 1000


requests[j].length == 2


0 <= u
j
, v
j
 <= n - 1


u
j
 != v
j

---

## 💻 Java Solution

```java
import java.util.*;
import java.io.*;

class Solution {
    
    //Classic Union-Find Algorithm to find Common Ancestor
    private int findParent(int[] parent, int index) {
        if(parent[index] == index) return index;
        return findParent(parent, parent[index]);
    }
   
    public boolean[] friendRequests(int n, int[][] restrictions, int[][] requests) {
        int resLength = restrictions.length, reqLength = requests.length;
        boolean[] result = new boolean[reqLength];
        int[] parent = new int[n];
        
        //Initially ith person's parent is i itself
        for(int i = 0; i < n; i++) parent[i] = i;
        

        for(int i = 0; i < reqLength; i++) {
            //finding the parents of the first person and second person of ith request
            int firstParent = findParent(parent, requests[i][0]);
            int secondParent = findParent(parent, requests[i][1]);
            
            //if they have same parents i.e. mutual friends they can be friends
            if(firstParent == secondParent) {
                result[i] = true;
                continue;
            }
            
            //iterating through the restrictions array to find whether the parents of first ans second person have a conflict 
            boolean flag = true;
            for(int j = 0; j < resLength; j++) {
                //finding parents of the restriction persons
                int firstRestriction = findParent(parent, restrictions[j][0]);
                int secondRestriction = findParent(parent, restrictions[j][1]);
                
                //if any of the parents are matching i.e. if the parents of first and second person have a mutual conflict they can't be friend
                if((firstRestriction == firstParent && secondRestriction == secondParent) || (secondRestriction == firstParent && firstRestriction == secondParent)) {
                    flag = false;
                    break;
                }
            }
            
            if(flag) {
                result[i] = true;
                parent[firstParent] = secondParent; //setting the common ancestor -> classic union find technique
            }
        }
        
        return result;
    }
}
```

---
*Auto-generated and documented via Gemma 4 on RTX 5060 GPU.*
