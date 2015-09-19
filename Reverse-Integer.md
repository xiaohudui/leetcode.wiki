## Reverse Integer
**mod , Integer digit , Spoiler**

[ACCode](https://github.com/xiaohudui/leetcode/blob/master/leetcode/src/easy/PalindromeNumber.java)

Note: what if the number is the numbers below, or is it possible that the result is overflow? 
> +0,-0,100,001,-100,Integer.MIN_VALUE,INTEGER.MAX_VALUE, 

### Question
Reverse digits of an integer.

>Example1: x = 123, return 321  
>Example2: x = -123, return -321

if the result overflow ,then return 0.

###Solution
#### digit mod 
Fetch the lowest digit of the original number. Then the result multiply ten and add the new digit as the new result.

Time constant

Space constant

```java
public class Solution {
    public int reverse(int x) {
        long res=0;
        boolean flag = x<0;
        x = Math.abs(x);
        while(x>0){
            int digit = x%10;
            res = res*10 + digit;
            x/=10;
        }
        if(res>Integer.MAX_VALUE){
        	return 0;
        }else{
        	return (int)(flag?-res:res);
        }
    }
}
```

### [back](easy)