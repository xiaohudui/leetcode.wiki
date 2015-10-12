## Same Tree
### Question

### Solutions
### Wrong Solution
Preorder and Inorder traversal can decide a certain tree. But when the it have duplicated nodes, they can be different trees.
```python
        t1 = []
        t2 = []
        if (not p) and (not q) :
            return True
        elif p and q and p.val == q.val:
            pass
        else:
            return False
        t1.append(p)
        t2.append(q)
        while t1 and t2:
            node1 = t1.pop();
            node2 = t2.pop();
            if node1.val != node2.val:
                return False
            if node1.right:
                t1.append(node1.right)
            if node1.left:
                t1.append(node1.left)
            if node2.right:
                t2.append(node2.right)
            if node2.left:
                t2.append(node2.left)
        if not (not t1 and not t2):
            return False
        t1 = []
        t2 = []
        while True:
            while p:
                t1.append(p)
                p = p.left
            while q:
                t2.append(q)
                q = q.left
            if not t1 or not t2:
                break
            node1 = t1.pop()
            node2 = t2.pop()
            if node1.val != node2.val:
                return False
            p = node1.right
            q = node2.right
        if not (not t1 and not t2):
            return False
        return True
```

### Solution
#### Recursive
```python
class Solution(object):
    def isSameTree(self, p, q):
        """
        :type p: TreeNode
        :type q: TreeNode
        :rtype: bool
        """
        if not p and not q:
            return True
        elif p and q and p.val == q.val:
            return self.isSameTree(p.left,q.left) and self.isSameTree(p.right,q.right)
        else :
            return False
```
#### No Recursive
```python
class Solution(object):
    def isSameTree(self, p, q):
        """
        :type p: TreeNode
        :type q: TreeNode
        :rtype: bool
        """
        s1 = []
        s2 = []
        s1.append(p)
        s2.append(q)
        while s1 and s2:
            p = s1.pop()
            q = s2.pop()
            if not p and not q:
                pass
            elif p and q and p.val == q.val:
                s1.append(p.right)
                s1.append(p.left)
                s2.append(q.right)
                s2.append(q.left)
            else:
                return False
        return not s1 and not s2
```
### [back](easy)