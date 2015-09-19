## ZigZag Conversion
**String , classified discussion**

[ACCode](https://github.com/xiaohudui/leetcode/blob/master/leetcode/src/easy/ZigZag.java)

### Question
The string **"PAYPALISHIRING"** is written in a zigzag pattern on a given number of rows like this: (you may want to display this pattern in a fixed font for better legibility)
```
P   A   H   N
A P L S I I G
Y   I   R
```
And then read line by line: **"PAHNAPLSIIGYIR"**
Write the code that will take a string and make this conversion given a number of rows:
```
string convert(string text, int nRows);
```
**convert("PAYPALISHIRING", 3)** should return **"PAHNAPLSIIGYIR"**.

### Solutions

#### simulate naive
Simulate the ZigZag put process,assign the other elements to -1,then read the matrix , find and add up the right elements.

Time O(N*N)

Space O(N*N)

```java
public class Solution {
    public String convert(String s, int numRows) {
    	String res="";
    	int N=s.length();
    	if(numRows==1){
    	    return s;
    	}
        int[][] chs=new int[numRows][N/2+1];
        for (int i = 0; i < chs.length; i++) {
			for (int j = 0; j < chs[0].length; j++) {
				chs[i][j]=-1;
			}
		}
        int index=0;
        int k=0;
        while(index<s.length()){
        	int j=0;
        	while(index<s.length() && j<numRows){
        		chs[j++][k]=s.charAt(index++);
        	}
        	j-=2;
        	k++;
        	while(index<s.length() && j>0){
        		chs[j--][k++]=s.charAt(index++);
        	}
        }
        for (int i = 0; i < chs.length; i++) {
			for (int j = 0; j < chs[0].length; j++) {
				if(chs[i][j]!=-1){
					res+=(char)chs[i][j];
				}
			}
		}
        return res;
    }
}
``` 

#### map relation classified discussion
If it is in the first or the last row, the interval between the converted adjacent elements is 2*(n-1).For the other rows, between the interval,there is another element.And it's index is prev+interval-2*rowNum.

Time O(N)

Space constant

```java
public class Solution {
    public String convert(String s, int numRows) {
    	String res="";
    	if(numRows==1){
    		return s;
    	}
    	int interval = 2*(numRows-1);
    	for (int i = 0; i < numRows; i++) {
			for (int j = i; j < s.length(); j+=interval) {
				res+=s.charAt(j);
				if(i!=0 && i!=numRows-1 && j+interval-2*i<s.length()){
					res+=s.charAt(j+interval-2*i);
				}
			}
		}
        return res;
    }
}
```

### [back](eazy)