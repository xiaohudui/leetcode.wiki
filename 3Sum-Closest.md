## 3Sum Closest
**Two Pointer**

### Question
Given an array S of n integers, find three integers in S such that the sum is closest to a given number, target. Return the sum of the three integers. You may assume that each input would have exactly one solution.
```
    For example, given array S = {-1 2 1 -4}, and target = 1.

    The sum that is closest to the target is 2. (-1 + 2 + 1 = 2).
```

### Solution
Similar to the question two sum, two pointer from the left and right, find all the possible answer and save. 

Time O(N*N)

Space constant

```python
class Solution(object):
    def threeSumClosest(self, nums, target):
        """
        :type nums: List[int]
        :type target: int
        :rtype: int
        """
        if len(nums)<3:
            return 0
        nums.sort()
        diff = target - (nums[0]+nums[1]+nums[2])
        for i in range(len(nums)-2):
            l = i + 1 
            r = len(nums) - 1
            while l < r :
                currDiff = target - nums[i] -nums[l] -nums[r]
                diff = diff if abs(diff) < abs(currDiff) else currDiff
                if nums[l] + nums[r] <target - nums[i]:
                    l += 1
                elif nums[l] + nums[r] > target - nums[i]:
                    r -=1
                else:
                    return target
        return target - diff 
```

### [back](medium)