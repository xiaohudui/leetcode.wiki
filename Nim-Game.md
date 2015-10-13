## Nim Game

### Question
You are playing the following Nim Game with your friend: There is a heap of stones on the table, each time one of you take turns to remove 1 to 3 stones. The one who removes the last stone will be the winner. You will take the first turn to remove the stones.

Both of you are very clever and have optimal strategies for the game. Write a function to determine whether you can win the game given the number of stones in the heap.

For example, if there are 4 stones in the heap, then you will never win the game: no matter 1, 2, or 3 stones you remove, the last stone will always be removed by your friend.

### Solution
List the first few items, and find Rules.
>
1 √  
2 √  
3 √  
4 ×  
5 √  
6 √  
7 √  
8 ×  

When there left 4*N+1, 4*N+2 or 4*N+3, you can always left 4*N after you have fetched. And now its your opponent's turn, according to the hypothesis before he can not win. But if you are in 4*N, your opponent can let you always in 4*N.  
```python
class Solution(object):
    def canWinNim(self, n):
        """
        :type n: int
        :rtype: bool
        """
        return n % 4 !=0
```

### [back](easy)