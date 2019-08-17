### For array problems:
* Consider sorting the array.
* Think double pointer.
* Divide and Conquer.
* For subarray sum related questions: prefix sum.

## Problems:
### 974. Subarray Sums Divisible by K

Given an array A of integers, return the number of (contiguous, non-empty) subarrays that have a sum divisible by K.
Example 1:
```
Input: A = [4,5,0,-2,-3,1], K = 5
Output: 7
Explanation: There are 7 subarrays with a sum divisible by K = 5:
[4, 5, 0, -2, -3, 1], [5], [5, 0], [5, 0, -2, -3], [0], [0, -2, -3], [-2, -3]
```
For brute force approach, we can calculate sum of each subarray, do modulo division of K. There can be n^2 subarray from array of length n. For each subarray, with taking sum will require O(n^3) time complexity. Space complexity is O(1).
Now, if we use dynamic programming, we can calculate sum of subarray [i,j] using the previously computed subarray sum [i+1, j-1]. Thus the time complexity will be O(n^2). But this will incur a space complexity of O(n^2) as well.
With prefix sum approach:
```
Subarray [i,j] can be represented as [0,j] - [0,i-1] or
[i,j] = [0,j] - [0,i-1]
So, for [i,j] to be divisible by K, ([0,j] - [0,i-1]) has to be divisible by K.
([0,j] - [0,i-1]) % K = 0
=>[0,j] % K = [0,i-1] % K
```
Which means, for two prefix sum [0,i-1] and [0,j], if remainder of modulo K is same then [i,j] will be divisible by K.
We can do a cumulative sum and find the remainder for each and note it down in a map.
Now, if there are two prefix i.e. [0,5] and [0,2] with same modulo, then subarray [3,5] will be divisible by K by above logic.<br />
So we can iterate over the modulo array, and for every remainder count n, there will be nC2 pairs which are divisible by K. To understand this, let's say three prefix [0,1], [0,3], [0,5] have same remainder. So the subarray divisible by K will be {[0,1],[0,3] -> {2,3}}, {[0,1],[0,5] -> [2,5]} etc. On top of that, the count from remainder 0 will be directly added.
To handle the negative remainder add K to the remainder and do a modulo again. Because adding K and doing a modulo with K nullifies the effect.
```
    public int subarraysDivByK(int[] A, int K) {
        int[] map = new int[K];
        
        int curSum = 0;
        for(int num : A) {
            curSum += num;
            map[(curSum % K + K) % K]++;
        }
        
        int totalSubArray = map[0];
        for(int count : map) {
            if(count > 1)
                totalSubArray += calcComb(count);
        }
        
        return totalSubArray;
    }
    
    public int calcComb(int n) {
        return (n * (n - 1)) / 2;
    }
```
