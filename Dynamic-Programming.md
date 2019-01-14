## 5. Longest Palindromic Substring.
### Description Given a string s, find the longest palindromic substring in s. You may assume that the maximum length of s is 1000.

N.B. This problem can come in two flavors, first we can calculate the length of the longest palindromic substring, and on another version we have to find which string is the longest palindromic substring.

We are only considering the case where we have to find the actual palindromic string, so we can't consider the recursion approach. The recursion approach is suitable for finding the maximum length from the decision tree.

Let's assume we have a string s=bbabc. We can use a tabular approach where we use a table of lxl where l is the length of the s. The table contains Boolean values. Each cell, tab[i][j] denotes whether s(i..j) is a palindrome.

Now, all cells where i > j are invalid. So, only the top-right half of the table will be used.

We'll work on filling up the table bottom up, where tab[0][l - 1] will be the last item to fill.

All string of length one will be palindrome. Fill the diagonal portion of the table where i = j with true.

Now we need to find all palindrome of length two, s(i..j) such as s(0..1), s(2..3). If s[i] == s[j] fill the cell with true, else false.

Now for length 3 to l, we'll 
![](https://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwji-N2pvezfAhXcFjQIHToaDUAQjRx6BAgBEAU&url=https%3A%2F%2Fwww.roomandboard.com%2Fcatalog%2Fdining-and-kitchen%2Ftables&psig=AOvVaw15aT7a275OqsAr8QDEu-Nh&ust=1547528038601075)
