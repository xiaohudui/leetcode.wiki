## Longest Palindromic Substring

**Palindrome String**

### Question 
Given a string S, find the longest palindromic substring in S. You may assume that the maximum length of S is 1000, and there exists one unique longest palindromic substring.

### Solutions

#### dp
From i to i+k is palindrome when i+1 to i+k-1 is palindrome and s[i] equals s[i+k]. That it,if s.charAt(i) equals s.charAt(i+k) and dp[i+1][i+k-1]==true,then dp[i][i+k]==true,max=Math.max(max,k+1).Travel order is first level cycle from palindrome length equals 1 to N,and in the inner cycle start point from 0 to N-k.

Time O(N*N)

Space O(N*N)

```java
public class Solution {
    public String longestPalindrome(String s) {
		if (s.length() == 0) {
			return "";
		}
		if (s.length() == 1) {
			return s;
		}
		boolean[][] isPanlindrome = new boolean[s.length()][s.length()];
		isPanlindrome[0][0] =true;
		for (int i = 1; i < isPanlindrome.length; i++) {
			isPanlindrome[i][i] = true;
			isPanlindrome[i][i - 1] = true;
		}
		int start = 0, end = 0;
		for (int k = 1; k < s.length(); k++) {
			for (int i = 0; k + i < s.length(); i++) {
				if (s.charAt(i) == s.charAt(i + k)) {
					isPanlindrome[i][i + k] = isPanlindrome[i + 1][i + k - 1];
					if (isPanlindrome[i][i + k]) {
						start = i;
						end = i + k;
					}
				} else {
					isPanlindrome[i][i + k] = false;
				}
			}
		}
		return s.substring(start, end + 1);       
    }
}
```

#### pivot Two Pointers
Find every pivot around max Palindrome. Pivot travels from i to 2*N-2, left pointer equals i/2 and right pointer equals (i+1)/2. If left equals right,then left-- and right++. max = right-left

Time O(N*N)

Space constant

```java
public class Solution {
	public String longestPalindrome(String s) {
		int max = 0;
		int left = 0;
		int right = 0;
		for (int i = 0; i < 2 * s.length() - 1; i++) {
			int l = i/2;
			int r = (i + 1) / 2;
			while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) {
				l--;
				r++;
			}
			if (max < r - l - 1) {
				max = r - l - 1;
				left = l + 1;
				right = r;
			}
		}
		return s.substring(left, right);
	}
}
```

### [back](medium)