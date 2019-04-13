* The depth of a node is the number of edges from the node to the tree's root node.
A root node will have a depth of 0.
* The height of a node is the number of edges on the longest path from the node to a leaf. A leaf node will have a height of 0.

## 617. Merge Two Binary Trees
Given two binary trees and imagine that when you put one of them to cover the other, some nodes of the two trees are overlapped while the others are not.

You need to merge them into a new binary tree. The merge rule is that if two nodes overlap, then sum node values up as the new value of the merged node. Otherwise, the NOT null node will be used as the node of new tree.

## 96. Unique Binary Search Trees
Given n, how many structurally unique BST's (binary search trees) that store values 1 ... n?

This is a very interesting problem. Let's F(n) represents the number of unique BST from n. Basically given n, we can construct binary search trees rooted at values from 1 to n. Now or each i ∈ n, the left of the tree rooted at i would be a subtree constructed from 1...i-1 and the right subtree would be constructed from i+i...n. So this is basically a divide and conquer problem. Now, i.e. the left subtree constructed from 1...i-1 is basically number of number of BST from i - 1, which is G(i-1). For example, if n = 4, we would construct BST rooted at 1,2,3 and 4. Now the number of BST rooted at i = 3 or F(3) would be, F(1...2) * F(4...4) or F(3-1) * F(4-3) or F(2) * F(1). As we can see, F(3) = F(2) * F(1). So it is a dynamic problem. To find for n, we can precompute the lower n values and use them to calculate upward. To find out BST from n, we have to compute the F(1)...F(n) and add all of them.

```
public int numTrees(int n) {
        int[] G = new int[n + 1];
        G[0] = 1;
        for(int i = 1; i <= n; i++) {
            int sum = 0;
            for(int j = 1; j <= i; j++)
                sum += G[j - 1] * G[i - j];
            G[i] = sum;
        }
        return G[n];
    }
``` 

