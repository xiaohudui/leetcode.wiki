## Add Digits
**Classified Discussion, Find Law**

### Question
Given a non-negative integer num, repeatedly add all its digits until the result has only one digit.

For example:

Given num = 38, the process is like: 3 + 8 = 11, 1 + 1 = 2. Since 2 has only one digit, return it.

Follow up:
Could you do it without any loop/recursion in O(1) runtime?

### Solutions

#### simulate the add process
```python
class Solution(object):
    def addDigits(self, num):
        """
        :type num: int
        :rtype: int
        """
        while(num>=10):
            sum = 0
            while(num>0):
                sum+=num%10
                num/=10
            num = sum
        return num
```

#### Find the law 
1-9 occur repeatedly.
```python
class Solution(object):
    def addDigits(self, num):
        """
        :type num: int
        :rtype: int
        """
        return 0 if num==0 else (num-1)%9+1
```
 
### [back](easy)