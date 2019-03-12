[Top down vs bottom up dynamic programming](https://www.geeksforgeeks.org/tabulation-vs-memoizatation/)
### https://www.youtube.com/watch?v=lDYIvtBVmgo
## 5. Longest Palindromic Substring.
### Description Given a string s, find the longest palindromic substring in s. You may assume that the maximum length of s is 1000.

N.B. This problem can come in two flavors, first we can calculate the length of the longest palindromic substring, and on another version we have to find which string is the longest palindromic substring.

We are only considering the case where we have to find the actual palindromic string, so we can't consider the recursion approach. The recursion approach is suitable for finding the maximum length from the decision tree.

Let's assume we have a string s=bbabc. We can use a tabular approach where we use a table of lxl where l is the length of the s. The table contains Boolean values. Each cell, tab[i][j] denotes whether s(i..j) is a palindrome.

Now, all cells where i > j are invalid. So, only the top-right half of the table will be used.

We'll work on filling up the table bottom up, where tab[0][l - 1] will be the last item to fill.

All string of length one will be palindrome. Fill the diagonal portion of the table where i = j with true.

![](https://github.com/sheikh-qzaman/sheikh-qzaman.github.io/blob/master/images/table1.jpg)

Now we need to find all palindrome of length two, s(i..j) such as s(0..1), s(2..3). If s[i] == s[j] fill the cell with true, else false.

![](https://github.com/sheikh-qzaman/sheikh-qzaman.github.io/blob/master/images/table2.jpg)

Now for length 3 to l, we have to fill the table. For all s(i..j) if s[i] == s[j] and s[i + 1][j -1] (s(i-1..j-1)), s[i][j] = True. For example, s[1..3], s[1][3] = True, because s[1] == s[3] and s[0..2] = True.
![](https://github.com/sheikh-qzaman/sheikh-qzaman.github.io/blob/master/images/table4.jpg)

After filling the full table we need to find the cell of highest length with value True. Instead of searching later, we can update the index of each cell which has value True. As the table is getting filled in increasing order of length, so these index will reflect the start and end index of the longest palindrome.
````
public String longestPalindrome(String s) {
        if (s.length() == 0 || s.length() == 1) return s;
        else if (s.length() == 2 && s.charAt(0) == s.charAt(1)) {
            return s;
        }
        boolean[][] tab = new boolean[s.length()][s.length()];
        int r = -1;
        int c = -1;

        // all substring length 1
        for(int i = 0; i < s.length(); i++) {
            tab[i][i] = true;
            r = i;
            c = i;
        }

        // all susbstring length 2
        for(int i = 0; i < s.length() - 1; i++) {
            if(s.charAt(i) == s.charAt(i + 1)) {
                tab[i][i + 1] = true;
                r = i;
                c = i + 1;
            }
        }

        // all other length
        for(int len = 3; len <= s.length(); len++) {
            for(int row = 0, col = row + len - 1; row < s.length() && col < s.length(); row++, col = row + len - 1) {
                if(s.charAt(row) == s.charAt(col) && tab[row + 1][col - 1]) {
                        tab[row][col] = true;
                        r = row;
                        c = col;
                }
            }
        }

        return s.substring(r, c + 1);
    }
````

## 62. Unique Paths
### Description
A robot is located at the top-left corner of a m x n grid (marked 'Start' in the diagram below).

The robot can only move either down or right at any point in time. The robot is trying to reach the bottom-right corner of the grid (marked 'Finish' in the diagram below).

How many possible unique paths are there?

### Solution
First of all, we can create a recursion tree from starting point (0,0). From (0,0), we have to options, going right (0,1) and going down (1,0). We can further go down the recursion tree until we reach (m,n). At that point return 1. So all the tree paths reaching (m,n) would return 1 and need to be aggregated at initial callpoint.

![](https://github.com/sheikh-qzaman/sheikh-qzaman.github.io/blob/master/images/tree1.jpg)

Now, as we can see, multiple nodes are getting computed again and again [i.e. (1,1)]. We can save the results of these nodes and use them as needed. This approach would result in top down or Memoization approach of Dynamic Programming.

On the other hand, we can use bottom up approach as well. The base case would be (m,n) = 1. Actually we can fill the bottom row and right most column with 1. Because from anywhere from those position there is only one way to reach (m,n). Now we can fill all the remaining cells summing up (i,j+1) and (i+1, j) to (i,j). (0,0) position will hold the total unique paths.

## 63. Unique Paths II
### Description
This problem is same as 62, but there are obstacles on the grid. 0 means obstacle, 1 means no obstacle.

### Solution
We can solve this either by top down or bottom up dynamic programming approach.

## 64. Minimum Path Sum
### Description
Given a m x n grid filled with non-negative numbers, find a path from top left to bottom right which minimizes the sum of all numbers along its path.

### Solution
This can be solved as a recursion tree as well. But we'll try to solve this as bottom up dynamic programming way straight forward. Now again the base case would be position (m,n). The cost is just A[m][n]. We take another m x n array and put the cost of reaching (m,n) from each position. We can also fill the bottom row and right column increasingly.

For example for the grid in Fig 1, We can calculate the base cases as in Fig 2. 

![](https://github.com/sheikh-qzaman/sheikh-qzaman.github.io/blob/master/images/table5.jpg)

Then all the other cases can be calculated as in Fig 3. For each cell (i,j), cost[i][j] = A[i][j] + min(A[i][j+1], A[i+1][j]).
cost[0][0] will be the min path sum.

## 91. Decode Ways
### Description
A message containing letters from A-Z is being encoded to numbers using the following mapping:

'A' -> 1
'B' -> 2
...
'Z' -> 26
Given a non-empty string containing only digits, determine the total number of ways to decode it.

### Solution
This is an interesting problem, somehow I couldn't recall how I solved it in bottom up approach. However let's analyze the recursion tree first.

![](https://github.com/sheikh-qzaman/sheikh-qzaman.github.io/blob/master/images/tree2.jpg)

As we can see from the recursion tree, we can take one number (2) or two numbers (26) and the rest of the subproblem can be solved recursively. After we consume all the numbers to the last we'll return 1. If any subtree is not decodable, we'll return 0. The aggregate will be computed at the root of the tree.

A top down solution will be trivial and we can improve the runtime by memoization. 

However how can we come up with the bottom up solution from the recursion tree.

As we can see from the first level, on the left subtree we decode 2, and remaining (615), on the right subtree we decode 26 and remaining (15). So basically for each digit at position i, we solve or rather use the previously calculated value of position i + 1 and i + 2. If we solve the base cases, s[n-1] and s[n-2] we can increasingly solve s[n-3]...s[0].
