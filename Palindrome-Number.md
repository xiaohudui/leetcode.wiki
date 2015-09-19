## Palindrome Number
**Palindrome, Integer digit, overflow**

[ACCode](https://github.com/xiaohudui/leetcode/blob/master/leetcode/src/easy/PalindromeNumber.java)

### Question
Determine whether an integer is a palindrome. Do this without extra space.

### Solutions
#### Reverse
Reverse the Integer, judge if it equals the original number.
```java
public class Solution {
    public boolean isPalindrome(int x) {
        int reverse=0;
        if(x<0){
        	return false;
        }
        int temp=x;
        while(x>0){
        	int digit = x %10;
        	reverse = reverse*10 +digit;
        	x/=10;
        }
        return temp==reverse;
    }
}
```
#### fetch digit

Fetch the first and the last digit, compare them.

Key algorithm: x%div/10 remove the head and the tail digit

```java
public class Solution {
	public boolean isPalindrome(int x) {
		if(x<0){
			return false;
		}
		int div = 1;
		while (div <= x / 10) {
			div *= 10;
		}
		while (div > 0 && x % 10 == x / div) {
			x = x%div/10;
			div /= 100;
		}
		return div == 0;
	}
}
``` 

### [back](easy)
