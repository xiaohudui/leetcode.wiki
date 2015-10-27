## Reverse Linked List
### Question
Reverse a singly linked list.

### Solution
**Note : ** `while not head:`(head is None continue) or `while head`(head is not None continue) 
```python
class Solution(object):
    def reverseList(self, head):
        """
        :type head: ListNode
        :rtype: ListNode
        """
        if not head or not head.next:
            return head
        p = head
        q = head.next
        while q:
            r = q.next
            q.next = p
            p = q
            q = r
        head.next = None
        return p
```
### [back](easy)