## Longest Common Prefix
**Simplify Code**

[ACCode](https://github.com/xiaohudui/leetcode/blob/master/leetcode/src/easy/LongestCommonPrefix.java)

### Question
>Write a function to find the longest common prefix string amongst an array of strings.

### Solution
Judge strs[i].charAt(j) equals to strs[0].charAt(j)

```java
public class Solution {
    public String longestCommonPrefix(String[] strs) {
    	if(strs == null || strs.length==0){
    		return "";
    	}
        int cnt=0;
        while(true){
        	for (int i = 0; i < strs.length; i++) {
				if(strs[i].length()<=cnt || strs[i].charAt(cnt)!=strs[0].charAt(cnt)){
					return strs[0].substring(0,cnt);
				}
			}
        	cnt++;
        }
    }
}
```

### [back](easy)