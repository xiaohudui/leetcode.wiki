## Roman to Integer
**Classified Discussion**

[ACCode](https://github.com/xiaohudui/leetcode/blob/master/leetcode/src/easy/RomantoInteger.java)

### Question
>Given a roman numeral, convert it to an integer.  
Input is guaranteed to be within the range from 1 to 3999.

### Solution
#### Judge to add
Judge if current is smaller than the left. True: minus it. False: add it.

```java
public class Solution {
	public int romanToInt(String s) {
		int res = 0;
		int[] map = new int[26];
		map['I' - 'A'] = 1;
		map['V' - 'A'] = 5;
		map['X' - 'A'] = 10;
		map['L' - 'A'] = 50;
		map['C' - 'A'] = 100;
		map['D' - 'A'] = 500;
		map['M' - 'A'] = 1000;
		for (int i = 0; i < s.length(); i++) {
			if (i + 1 < s.length() && map[s.charAt(i) - 'A'] < map[s.charAt(i + 1) - 'A']) {
				res -= map[s.charAt(i) - 'A'];
			} else {
				res += map[s.charAt(i) - 'A'];
			}
		}
		return res;
	}
}
```

[back](easy)