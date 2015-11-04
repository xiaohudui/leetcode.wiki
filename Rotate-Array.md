## Rotate Array
### Question
Rotate an array of n elements to the right by k steps.

For example, with n = 7 and k = 3, the array `[1,2,3,4,5,6,7]` is rotated to `[5,6,7,1,2,3,4]`.

Note:
Try to come up as many solutions as you can, there are at least 3 different ways to solve this problem.

### Solution
#### Copy
Auxiliary Array  
Space : O(N)  
Time : O(N)  
**Note： **
nums = temp[::] doesn't work, nums pointed area is unchanged. nums pointed to a new area.
```python
class Solution(object):
    def rotate(self, nums, k):
        """
        :type nums: List[int]
        :type k: int
        :rtype: void Do not return anything, modify nums in-place instead.
        """
        n = len(nums)
        temp = [0]*n
        for i in xrange(n):
            temp[(i+k)%n] = nums[i]
        for i in xrange(n):
            nums[i] = temp[i]
```

#### Reverse  
Reverse the head, reverse the tail, and reverse the whole array.
```python
class Solution(object):
    def rotate(self, nums, k):
        """
        :type nums: List[int]
        :type k: int
        :rtype: void Do not return anything, modify nums in-place instead.
        """
        n = len(nums)
        k = k % n
        for i in xrange((n-k)/2):
            nums[i],nums[n-k-1-i] = nums[n-k-1-i],nums[i]
        for i in xrange(n-k,n-k/2):
            nums[i],nums[n-1-(i-(n-k))] = nums[n-1-(i-(n-k))],nums[i]
        for i in xrange(n/2):
            nums[i],nums[n-1-i] = nums[n-1-i],nums[i]
```

### [back](Unsolved)