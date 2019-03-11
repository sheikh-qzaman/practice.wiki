Leetcode Backtracking patterns: 
* https://leetcode.com/problems/permutations/discuss/18239/A-general-approach-to-backtracking-questions-in-Java-(Subsets-Permutations-Combination-Sum-Palindrome-Partioning)
* https://medium.com/leetcode-patterns/leetcode-pattern-3-backtracking-5d9e5a03dc26

Backtracking is a form of recursive solution where the result contains a set instead of a single value. So we have to explore all the branches of the recursion tree. However some of the branches will not be visited due to constraints. Backtracking will always involve maintaining an intermediate data structure. The data structure needs to be adjusted after returning from each recursive call. Let's take finding permutation for example. Here we're given an array i.e. A = [1,2,3]. We need to find all the permutations of A. How to approach this problem? Well, first of all we need to start with each element in A as first item of the permutation. 

![](https://github.com/sheikh-qzaman/sheikh-qzaman.github.io/blob/master/images/bt2.jpg)

In each recursive call we'll start from the beginning of the array and add an element into the temporary list T. Now we don't want to add same element twice, so we'll check whether the element already exists. We loop until we find an element not present in T and add it. If the length of T is the same as A, that permutation is ready and we insert into the result list. As T will be preserved across recursion, we need to remove the last element after each recursion finishes.
Note that, in each iteration we need to start from index 0.

````
public List<List<Integer>> permute(int[] nums) {
    List<List<Integer>> list = new ArrayList<>();
    permuteHelper(nums, new ArrayList<>(), list);
    return list;
}     
public void permuteHelper(int[] nums, List<Integer> tmpList, List<List<Integer>> list) {
    if (tmpList.size() == nums.length) list.add(new ArrayList<>(tmpList));
    else {
        for (int i = 0; i < nums.length; i++) {
            if (!tmpList.contains(nums[i])) {
                tmpList.add(nums[i]);
                permuteHelper(nums, tmpList, list);
                tmpList.remove(tmpList.size() - 1);
            }
        }
    }
}
````

Now if array A contains duplicate elements, how do we handle it? Our previous condition check for whether the element already exists in the temporary list won't work. We have to be more specific on which element is being used. We can maintain a boolean array representing which specific index element is being used. If any element is being used we skip it. But to avoid including same permutation twice, for example if A=[3,1,3'], there will be two permutation {3,1,3'} and {3',1,3}. They are essentially same permutation. To address this we need to sort the input array. The idea is if the second duplicate element occurs and the first one doesn't occur that's a duplicate permutation. Because if this was going to be a unique permutation, that would have been covered by the first duplicate element anyway. So every time we encounter a number (i) we check whether the previous number (i - 1) is same and if i - 1 element is not being used, discard this branch.

Subsets: Finding all subsets will require some changes from permutation problem. In the permutation problem we add the temp list when the length become the same as the array. In case of subset we'll add the temp list each time an element is added. Furthermore, the start index of each call has to be started after the index of last call. So we'll pass the start index from the recursive call (i + 1).
If the input array contains duplicate items, we need to discard the duplicate items. If i and i - 1 are same, only time we include item i is when the i == start, i.e. on the leftmost branch.

Word Search: 
```
board =
[
  ['A','B','C','E'],
  ['S','F','C','S'],
  ['A','D','E','E']
]

Given word = "ABCCED", return true.
```

Here we need to search the given word from each position of the board. So there will be a loop for the length of the board. From that loop we can do a dfs to search the given word. As from every position we can go left, right, up and down, we need to maintain a visited array. The key here is, whenever we've finished visiting the node, we need to update the visited flag, otherwise other paths won't be able to visit that node again.

![](https://github.com/sheikh-qzaman/sheikh-qzaman.github.io/blob/master/images/bt3.jpg)

```
public boolean exist(char[][] M, String S) {
        boolean[][] visited;

        for (int l = 0; l < M.length; l ++) {
            for (int m = 0; m < M[0].length; m++) {
                visited = new boolean[M.length][M[0].length];
                if (dfs2(M, S, l, m, 0, visited)) {
                    return true;
                }
            }
        }
        return false;
    }

    public boolean dfs2(char[][] M, String S, int l, int m, int x, boolean[][] visited) {
        if (l < 0 || l >= M.length || m < 0 || m >= M[0].length) {
            return false;
        } else if (visited[l][m]) {
            return false;
        }
        else if (M[l][m] == S.charAt(x) && x == S.length() - 1) {
            return true;
        } else if (M[l][m] == S.charAt(x)) {
            visited[l][m] = true;
            boolean b = dfs2(M, S, l + 1, m, x + 1, visited) || dfs2(M, S, l - 1, m, x + 1, visited) ||
                    dfs2(M, S, l, m + 1, x + 1, visited) || dfs2(M, S, l, m - 1, x + 1, visited);
            visited[l][m] = false;
            return b;
        } else {
            return false;
        }
    }
```