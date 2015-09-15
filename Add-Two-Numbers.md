## Add Two Nums
***LinkedList Math***

### Question
You are given two linked lists representing two non-negative numbers. The digits are stored in reverse order and each of their nodes contain a single digit. Add the two numbers and return it as a linked list.

Input: (2 -> 4 -> 3) + (5 -> 6 -> 4)
Output: 7 -> 0 -> 8

### Slutions

Time O(N)

Space constant

simulate the manual computation,judge if l1 l2 is null in the while to avoid implement it with three while 
```java
public class Solution {
	public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
		ListNode head = null;
		ListNode prev = null;
		boolean firstRun = true;
		int carry = 0;
		while (l1 != null || l2 != null) {
			int val = 0;
			if (l1 != null) {
				val += l1.val;
				l1 = l1.next;
			}
			if (l2 != null) {
				val += l2.val;
				l2 = l2.next;
			}
			val += carry;
			carry = val / 10;
			ListNode curr = new ListNode(val % 10);
			if (firstRun) {
				head = curr;
				firstRun = false;
			} else {
				prev.next = curr;
			}
			prev = curr;
		}
		if (carry != 0) {
			prev.next = new ListNode(carry);
		}
		return head;
	}
}
```

### [back](medium)