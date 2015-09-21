## Integer to Roman
**classified discussion**

### Question
>Given an integer, convert it to a roman numeral.  
Input is guaranteed to be within the range from 1 to 3999.

### Solution
#### Classify with Map
Resolve it to find every digit, then list all possible situations with a map.
```java
public class Solution {
	public String intToRoman(int num) {
		String[][] nums = {{"", "I", "II", "III", "IV", "V", "VI", "VII", "VIII", "IX"},
				{"", "X", "XX", "XXX", "XL", "L", "LX", "LXX", "LXXX", "XC"},
				{"", "C", "CC", "CCC", "CD", "D", "DC", "DCC", "DCCC", "CM"}, 
				{"", "M", "MM", "MMM"}};
		String res = "";
		for (int i = 0; i < nums.length; i++) {
			int digit = num % 10;
			res = nums[i][digit] + res;
			num /= 10;
		}
		return res;
	}
}
```

### [back](medium)