## Lowest Common Ancestor of a Binary Search Tree
### Question
Given a binary search tree (BST), find the lowest common ancestor (LCA) of two given nodes in the BST.

According to the definition of LCA on Wikipedia: “The lowest common ancestor is defined between two nodes v and w as the lowest node in T that has both v and w as descendants (where we allow a node to be a descendant of itself).”
>       _______6______  
       /              \  
     ___2__          ___8__  
    /      \        /      \
    0      _4       7       9    
         /  \  
         3   5  

For example, the lowest common ancestor (LCA) of nodes 2 and 8 is 6. Another example is LCA of nodes 2 and 4 is 2, since a node can be a descendant of itself according to the LCA definition.

### Solutions 
#### Path Cross Point
Find root to p and q path, and the cross point is the lowest ancestor.
'''java
package easy;

import java.util.ArrayList;
import java.util.List;

import util.TreeNode;

public class LowestCommonAncestorofaBinarySearchTree {
	public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
		if(root==null){
			return root;
		}
		List<TreeNode> route1 = new ArrayList<TreeNode>();
		List<TreeNode> route2 = new ArrayList<TreeNode>();
		TreeNode node=root;
		while(true){
			route1.add(node);
			if(node.val>p.val){
				node=node.left;
			}else if(node.val<p.val){
				node=node.right;
			}else{
				break;
			}
		}
		node=root;
		while(true){
			route2.add(node);
			if(node.val>q.val){
				node=node.left;
			}else if(node.val<q.val){
				node=node.right;
			}else{
				break;
			}
		}
		int i=0;
		while(i < route1.size() && i< route2.size() && route1.get(i)==route2.get(i)) {
			i++;
		}
		return route1.get(i-1);
	}
}
'''

#### Binary Search Tree
The lowest ancestor's value is between of p and q.
```python
class Solution(object):
    def lowestCommonAncestor(self, root, p, q):
        """
        :type root: TreeNode
        :type p: TreeNode
        :type q: TreeNode
        :rtype: TreeNode
        """
        if not root or not p or not q:
            return None
        while True:
            if root.val>p.val and root.val>q.val:
                root = root.left
            elif root.val<p.val and root.val<q.val:
                root = root.right
            else:
                return root
```  

### [back](easy)