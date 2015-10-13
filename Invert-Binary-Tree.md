## Invert Binary Tree
### Question
Invert a binary tree.
>    4  
   /   \  
  2     7  
 / \   / \  
1   3 6   9  

to
>    4  
   /   \  
  7     2  
 / \   / \  
9   6 3   1  

### Solution 
Recursive, switch left and right then return root until root == None or root.left == None and root.right== None.  

```python
class Solution(object):
    def invertTree(self, root):
        """
        :type root: TreeNode
        :rtype: TreeNode
        """
        if not root:
            return None
        elif not root.left and not root.right:
            return root
        else:
            node = root.left
            root.left = root.right
            root.right = node
            self.invertTree(root.left)
            self.invertTree(root.right)
            return root
```

### [back](easy)