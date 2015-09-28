## Minimum Depth of Binary Tree
**Tree, Level Order Traversal**

### Question
Given a binary tree, find its minimum depth.

The minimum depth is the number of nodes along the shortest path from the root node down to the nearest leaf node.

### Solutions

#### Recursive
```python
class Solution(object):
    def minDepth(self, root):
        """
        :type root: TreeNode
        :rtype: int
        """
        if root == None :
            return 0
        elif root.left == None and root.right == None:
            return 1
        elif root.left == None and not root.right == None:
            return self.minDepth(root.right)+1
        elif not root.left == None and root.right == None:
            return self.minDepth(root.left)+1
        else:
            return min(self.minDepth(root.left),self.minDepth(root.right))+1
```

#### Not Recursive
```python
from Queue import Queue

class Solution(object):
    def minDepth(self, root):
        """
        :type root: TreeNode
        :rtype: int
        """
        queue = Queue()
        if root == None :
            return 0
        queue.put(root)
        level = 0
        curr = 1
        next = 0 
        while not queue.empty():
            node = queue.get()
            curr -= 1
            if node.left == None and node.right == None:
                break
            if not node.left == None:
                queue.put(node.left)
                next += 1
            if not node.right == None:
                queue.put(node.right)
                next += 1
            if curr == 0 :
                curr = next
                next = 0
                level += 1
        return level+1
```

### [back](easy)