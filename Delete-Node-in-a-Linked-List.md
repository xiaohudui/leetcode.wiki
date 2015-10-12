## Delete Node in a Linked List
### Question
Write a function to delete a node (except the tail) in a singly linked list, given only access to that node.

Supposed the linked list is 1 -> 2 -> 3 -> 4 and you are given the third node with value 3, the linked list should become 1 -> 2 -> 4 after calling your function.

### Solutions
#### Forward one by one, delete the tail
Only know the previous node can we delete current node. Now we only know the current node, we cant't delete it, but we can change the node value.

```python
from ListNode import ListNode

class Solution(object):
    def deleteNode(self, node):
        """
        :type node: ListNode
        :rtype: void Do not return anything, modify node in-place instead.
        """
        pre = node
        cur = node.next
        while cur.next != None :
            pre.val = cur.val
            pre = cur
            cur = cur.next
        pre.val = cur.val
        pre.next = None
``` 

#### Forward next, delete next
```python
class Solution(object):
    def deleteNode(self, node):
        """
        :type node: ListNode
        :rtype: void Do not return anything, modify node in-place instead.
        """
        node.val = node.next.val
        node.next = node.next.next
```

### [back](easy)