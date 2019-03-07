Leetcode Backtracking patterns: 
* https://leetcode.com/problems/permutations/discuss/18239/A-general-approach-to-backtracking-questions-in-Java-(Subsets-Permutations-Combination-Sum-Palindrome-Partioning)
* https://medium.com/leetcode-patterns/leetcode-pattern-3-backtracking-5d9e5a03dc26

Backtracking is a form of recursive solution where the result contains a set instead of a single value. So we have to explore all the branches of the recursion tree. However some of the branches will not be visited due to constraints. Backtracking will always involve maintaining an intermediate data structure. The data structure needs to be adjusted after returning from each recursive call. Let's take finding permutation for example. Here we're given an array i.e. A = [1,2,3]. We need to find all the permutations of A. How to approach this problem? Well, first of all we need to start with each element in A as first item of the permutation. 

![](https://github.com/sheikh-qzaman/sheikh-qzaman.github.io/blob/master/images/bt2.jpg)

In each recursive call we'll start from the beginning of the array and add an element into the temporary list T. Now we don't want to add same element twice, so we'll check whether the element already exists. We loop until we find an element not present in T and add it. If the length of T is the same as A, that permutation is ready and we insert into the result list. As T will be preserved across recursion, we need to remove the last element after each recursion finishes.
Note that, in each iteration we need to start from index 0.

`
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
`