## Integer to Roman
**classified discussion**

[ACCode](https://github.com/xiaohudui/leetcode/blob/master/leetcode/src/medium/IntegertoRoman.java)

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
#### Simplify the map
From biggest to smallest, avoiding the judgment. Simplify the map.

```java
public class Solution {
	public String intToRoman(int num) {
		String res = "";
		String[] symbol = {"M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"};
		int[] value = {1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1};
		for (int i = 0; i < value.length; i++) {
			while(num>=value[i]){
				res+=symbol[i];
				num-=value[i];
			}
		}
		return res;
	}
}
```
### [back](medium)