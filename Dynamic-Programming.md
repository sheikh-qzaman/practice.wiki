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

