## Single Number III
### Question
Given an array of numbers nums, in which exactly two elements appear only once and all the other elements appear exactly twice. Find the two elements that appear only once.

For example:

Given nums = [1, 2, 1, 3, 2, 5], return [3, 5].

**Note:**  
The order of the result is not important. So in the above example, [5, 3] is also correct.
Your algorithm should run in linear runtime complexity. Could you implement it using only constant space complexity?

### Solution
A Xor B equals Xor the whole array. Every 1 bit in AxorB can separate A and B. xor & (-xor) is equals num that last 1 bit in xor and other bits 0. n&(~(n-1)) has the same effect.
```python
class Solution(object):
    def singleNumber(self, nums):
        """
        :type nums: List[int]
        :rtype: List[int]
        """
        xor = reduce(operator.xor,nums)
        separator = xor & (~(xor-1))
        ans = reduce(operator.xor,filter(lambda x:x & separator,nums))
        return [ans,ans^xor]
```
### [back](Unsolved)