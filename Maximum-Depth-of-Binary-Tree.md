## Maximum Depth of Binary Tree
**Tree, Level Order Traversal**

### Question
Given a binary tree, find its maximum depth.

The maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.

### Solutions
#### Not Recursive
Level order traversal,until to the last one.
```python
import Queue

class Solution(object):
    def maxDepth(self, root):
        """
        :type root: TreeNode
        :rtype: int
        """
        queue = Queue.Queue()
        if root==None:
            return 0;
        queue.put(root)
        curr = 1
        next = 0
        level = 0
        while not queue.empty():
            node = queue.get()
            curr -= 1
            if not node.left == None:
                next += 1
                queue.put(node.left)
            if not node.right == None:
                next += 1
                queue.put(node.right)
            if curr == 0:
                curr = next
                level += 1
                next = 0
        return level
```
### Recursive
```python
class Solution(object):
    def maxDepth(self, root):
        """
        :type root: TreeNode
        :rtype: int
        """
        if root == None :
            return 0
        return max(self.maxDepth(root.left),self.maxDepth(root.right))+1
```
### [back](easy)