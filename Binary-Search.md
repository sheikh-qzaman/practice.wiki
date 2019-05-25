* To find the midpoint use: ```mid = lo + (hi - lo)/2```. If we use ```mid = (hi + lo) / 2```, it can cause overflow if _hi_ is equal to Integer.MAX_VALUE or _hi + lo_ becomes greater than Integer.MAX_VALUE.
* For a binary search to find a _target_ we do a standard binary search.
```
public int search(int[] nums, int target) {
	int lo = 0, hi = nums.length - 1;
	while (lo <= hi) {
	    int mid = lo + (hi - lo) / 2;
	    if (target == nums[mid]) return mid;
	    else if (target < nums[mid]) hi = mid - 1;
	    else lo = mid + 1;
	}

	return  -1;
 }
```
Notice, here we're looping until lo <= hi. At each iteration we're discarding half the array. In the last step, there will be only one element. If that element is not the target element, the array doesn't contain target.
* If the array is rotated at some pivot point, we need to first find the point where the array is rotated or in other words, we need to find the smallest element in the array. i.e. for array ```[5,6,7,1,2,3,4]``` we need to find the index of 1. Then we can search on either half of the array depending on where target might reside.
To find the pivot point, we calculate the midpoint as before. Now if the mid is in fact the pivot, ```nums[mid] < nums[mid - 1]``` we can return, otherwise either left or right subarray of mid will contain pivot. If ```nums[mid] > nums[hi]``` we can only search on right side and vice versa. Eventually there will only be one element. Now the problem is if the array is rotated n positions, which means the array is not rotated at all, first element will be the pivot element. But when we're comparing the mid(0) with mid(-1), that's invalid. So we have to take care of this case beforehand.
```
public int search(int[] nums) {
    int lo = 0, hi = nums.length - 1;
    // check if the array is sorted
    if (nums[lo] < nums[hi]) return lo;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] < nums[mid - 1]) return mid;
        else if (nums[mid] > nums[hi]) lo = mid + 1;
        else hi = mid - 1;
    }

    return  lo;
}
```
The above code still doesn't work. Whenever, our mid is first element, ```nums[mid] < nums[mid - 1]``` condition will fail. Now, we can add some check for that, but that is rather messy. If we don't do the check whether mid is actually the pivot element, eventually we'll be left with one element and that will be the pivot. Here, we're not checking whether the mid is the pivot but rather discarding half of array each time until we're left with one element. Notice, when right subarray contains the pivot, we adjust ```lo``` to ```mid + 1```, else ``` hi = mid``` because we mid itself can be pivot. Also we can't loop until ```lo <= hi``` as that will loop infinitely. So, we have to loop until ```lo < hi```. 
* How to find element less than target?
```
public int search(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }

    if (nums[lo] >= target) return lo - 1;
    else return lo;
}
```
Here we're not finding an actual element but reducing the search to a single element. Now, if mid is less than target mid can still be the answer, but we are discarding mid by ```lo = mid + ``` the reason being when we are down to two elements, mid will be the first element. In that case we'll be in infinite loop with lo always being mid and mid always being the first element. For the case where mid is greater than target there is no problem of discarding mid as mid will not be part of the solution. So, after the loop finishes we've to check whether lo is actually greater or equal to target or not and adjust accordingly.