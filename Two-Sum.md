## Two Sum
***Array , HashMap***

### Question
Given an array of integers, find two numbers such that they add up to a specific target number.

The function twoSum should return indices of the two numbers such that they add up to the target, where index1 must be less than index2. Please note that your returned answers (both index1 and index2) are not zero-based.

You may assume that each input would have exactly one solution.

Input: numbers={2, 7, 11, 15}, target=9
Output: index1=1, index2=2

### Solutions
### Sort , head/tail Pointer 
sort the array first,then move the head and tail pointer until the sum equals target. 

Time O(N*logN)

Space O(N)

```java
public class Solution {
	public int[] twoSum(int[] nums, int target) {
		int[] res = new int[2];
		if (nums == null || nums.length == 0) {
			return res;
		}
		int[] copy = new int[nums.length];
		System.arraycopy(nums, 0, copy, 0, nums.length);
		Arrays.sort(nums);
		int l = 0;
		int r = nums.length - 1;
		while (l < r) {
			if (nums[l] + nums[r] < target) {
				l++;
			} else if (nums[l] + nums[r] > target) {
				r--;
			} else {
				break;
			}
		}
		for (int i = 0; i < copy.length; i++) {
			if (copy[i] == nums[l] || copy[i] == nums[r]) {
				if (res[0] == 0) {
					res[0] = i + 1;
				} else {
					res[1] = i + 1;
				}
			}
		}
		return res;
	}
}
```
### HashMap
put target-nums[i] into the map, if nums[j] has already in the map, i and j is the answer.

Time O(N)

Space O(N)

```java
public class Solution {
	public int[] twoSum(int[] nums, int target) {
		int[] res = new int[2];
		Map<Integer, Integer> map = new HashMap<Integer, Integer>();
		for (int i = 0; i < nums.length; i++) {
			if (map.containsKey(nums[i])) {
				res[0] = map.get(nums[i]) + 1;
				res[1] = i + 1;
			} else {
				map.put(target - nums[i], i);
			}
		}
		return res;
	}
}
```

### [back](medium)