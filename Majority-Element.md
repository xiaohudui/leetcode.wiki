## Majority Element
### Question
Given an array of size n, find the majority element. The majority element is the element that appears more than ⌊ n/2 ⌋ times.

You may assume that the array is non-empty and the majority element always exist in the array.

### Solution
#### Bit Operation
Every digit of the Majority Element is sure the majority digits, and the majority digit is sure the digit of the Majority Element.
```java
public class Solution {
	public int majorityElement(int[] nums) {
		int res = 0;
		for (int i = 0; i < 32; i++) {
			int cnt = 0;
			for (int num : nums) {
				cnt += num >> i & 1;
			}
			if (cnt > nums.length / 2) {
				res |= 1 << i;
			}
		}
		return res;
	}
}
```

#### Candidate
Traversal the nums, when it's the candidate, add one,otherwise minus one. When count comes to zero, then let the current value be the candidate. One majority element by one none majority element, the majority will finally left.
```python
class Solution(object):
    def majorityElement(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        candidate, cnt = 0,0
        for num in nums:
            if cnt == 0:
                candidate = num
                cnt = 1
            elif num == candidate:
                cnt += 1
            else:
                cnt -=1
        return candidate
``` 

### [back](easy)