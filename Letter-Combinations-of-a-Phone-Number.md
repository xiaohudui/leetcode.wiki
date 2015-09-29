## Letter Combinations of a Phone Number
**Backtracking, Combination**

### Question 
Given a digit string, return all possible letter combinations that the number could represent.

A mapping of digit to letters (just like on the telephone buttons) is given below.

![mapping](https://github.com/xiaohudui/leetcode/blob/master/leetcode/image/%23%2017%20Letter%20Combination%20of%20a%20Phone%20Number.png)
```
Input:Digit string "23"
Output: ["ad", "ae", "af", "bd", "be", "bf", "cd", "ce", "cf"].
```
**Note:**

Although the above answer is in lexicographical order, your answer could be in any order you want.

### Solutions
#### Backtracking
DFS

**Note**  
When digit equals 1, backtracking can't continue.
```python
class Solution(object):
    def letterCombinations(self, digits):
        """
        :type digits: str
        :rtype: List[str]
        """
        lst = []
        if digits == "":
            return lst
        strs = [" ","","abc","def","ghi","jkl","mno","pqrs","tuv","wxyz"]
        self.helper(digits,0,lst,strs,"")
        return lst
    def helper(self,digits,index,lst,strs,str):
        if index == len(digits):
            lst.append(str)
            return
        length = len(strs[int(digits[index])])
        if length == 0:
            self.helper(digits,index+1,lst,strs,str)
        else:
            for i in range(length):
                self.helper(digits,index+1,lst,strs,str+strs[int(digits[index])][i])
```
#### Auxiliary List
Auxiliary list used to add new character for each element already in list.
```python
class Solution(object):
    def letterCombinations(self, digits):
        """
        :type digits: str
        :rtype: List[str]
        """
        lst = []
        if digits == "":
            return lst
        lst.append("")
        strs = [" ","","abc","def","ghi","jkl","mno","pqrs","tuv","wxyz"]
        for digit in digits:
            auxiliaryList = []
            for str in lst:
                for ch in strs[int(digit)]:
                    auxiliaryList.append(str+ch)
            lst = auxiliaryList
        return lst
```

### [back](medium)