## Longest Substring Without Repeating Characters
**HashTable Two Pointers**

### Question
Given a string, find the length of the longest substring without repeating characters. For example, the longest substring without repeating letters for "abcabcbb" is "abc", which the length is 3. For "bbbbb" the longest substring is "b", with the length of 1.

### Solutions
#### HashMap
Key->s.charAt(i) Value->i, when encounter duplication at j, clear the map,and reset the map values from map.get(j)->j.
Time O(N*N)
Space O(N)
```java
public class Solution {
    public int lengthOfLongestSubstring(String s) {
        int max=0;
        Map<Character,Integer> map = new HashMap<Character,Integer>();
        for(int i=0;i<s.length();i++){
            if(map.containsKey(s.charAt(i))){
                max = max>map.size()?max:map.size();
                int index=map.get(s.charAt(i));
                map.clear();
                while(index<i){
                    index++;
                    map.put(s.charAt(index),index);
                }
            }else{
                map.put(s.charAt(i),i);
            }
        }
        max = max>map.size()?max:map.size();
        return max;
    }
}
``` 
### Two Pointer HashMap
Map is the same as above, but this time use a pointer to record the duplicated point, and consider i-p as the possible max length.
Time O(N)
Space O(N)
```java
public class Solution {
    public int lengthOfLongestSubstring(String s) {
        int max=0;
        Map<Character,Integer> map = new HashMap<Character,Integer>();
        int p=-1;
        for(int i=0;i<s.length();i++){
            if(map.containsKey(s.charAt(i)) && map.get(s.charAt(i))>p){
                p = map.get(s.charAt(i));
                map.put(s.charAt(i), i);
            }else{
                map.put(s.charAt(i),i);
            }
            max = max>i-p?max:i-p;
        }
        return max;
    }
}
```

### [back](medium)