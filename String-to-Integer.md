## String to Integer

**Spoiler , Integer , Overflow**

[ACCode](https://github.com/xiaohudui/leetcode/blob/master/leetcode/src/easy/String2Integer.java)

Note: Simple problem like this kind is particularly need attention to spoilers.

#### Spoilers:

* +0, -0, 001
* Integer.MIN_VALUE 
* space, not digit characters, middle space
* Long Overflow

### Question
Implement atoi to convert a string to an integer.

Hint: Carefully consider all possible input cases. If you want a challenge, please do not see below and ask yourself what are the possible input cases.

Notes: It is intended for this problem to be specified vaguely (ie, no given input specs). You are responsible to gather all the input requirements up front.

Requirements for atoi:
The function first discards as many whitespace characters as necessary until the first non-whitespace character is found. Then, starting from this character, takes an optional initial plus or minus sign followed by as many numerical digits as possible, and interprets them as a numerical value.

The string can contain additional characters after those that form the integral number, which are ignored and have no effect on the behavior of this function.

If the first sequence of non-whitespace characters in str is not a valid integral number, or if no such sequence exists because either str is empty or it contains only whitespace characters, no conversion is performed.

If no valid conversion could be performed, a zero value is returned. If the correct value is out of the range of representable values, INT_MAX (2147483647) or INT_MIN (-2147483648) is returned.

### Solution
**Watch Points**  
* Define the result as long can also overflow.
* Equal or less than Integer.MIN_VALUE return Integer.MIN_VALUE.Greater than Integer.MAX_VALUE return Integer.MAX_VALUE
```java
public class Solution {
	public int myAtoi(String str) {
		str = str.trim();
		long res = 0;
		boolean flag = false;
		if (str.startsWith("-")) {
			flag = true;
			str = str.substring(1);
		} else if (str.startsWith("+")) {
			str = str.substring(1);
		}
		for (int i = 0; i < str.length() && Character.isDigit(str.charAt(i)) && i <11; i++) {
			res = res * 10 + (str.charAt(i) - '0');
		}
		if (res == 0) {
			return 0;
		} else if (res > Integer.MAX_VALUE) {
			return flag?Integer.MIN_VALUE:Integer.MAX_VALUE;
		} else {
			return (int) (flag ? -res : res);
		}
	}
}
```

### [back](easy)