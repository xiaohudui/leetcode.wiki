## Move Zeroes
### Question
Given an array nums, write a function to move all 0's to the end of it while maintaining the relative order of the non-zero elements.

For example, given nums = [0, 1, 0, 3, 12], after calling your function, nums should be [1, 3, 12, 0, 0].

### Solutions
#### Naive
Move the non-zero to head,assign zero to the tail.
```python
class Solution(object):
    def moveZeroes(self, nums):
        """
        :type nums: List[int]
        :rtype: void Do not return anything, modify nums in-place instead.
        """
        cnt = 0
        for num in nums:
            if num:
                nums[cnt]=num
                cnt +=1
        nums[cnt:] = [0]*(len(nums)-cnt)
```

#### Two Pointer
One point to the non-zero, and one point to the current element.

```python
class Solution(object):
    def moveZeroes(self, nums):
        """
        :type nums: List[int]
        :rtype: void Do not return anything, modify nums in-place instead.
        """
        p = 0
        for i in range(len(nums)):
            if nums[i]:
                temp = nums[i]
                nums[i] = nums[p]
                nums[p] = temp
                p += 1
```

### [back](easy)

