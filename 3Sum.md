## 3Sum
**Two Pointers**

[ACCode](https://github.com/xiaohudui/leetcode/blob/master/leetcode/src/medium/ThreeSum.java)

### Question
>Given an array S of n integers, are there elements a, b, c in S such that a + b + c = 0? Find all unique triplets in the array which gives the sum of zero.

>Note:
>Elements in a triplet (a,b,c) must be in non-descending order. (ie, a ≤ b ≤ c)
The solution set must not contain duplicate triplets.
>```
>    For example, given array S = {-1 0 1 2 -1 -4},
>
    A solution set is:
    (-1, 0, 1)
    (-1, -1, 2)
>```

### Solution
**Two Sum skip duplications**
#### Judge to Skip
Sort the array. Traversal from the tail to head can add the current element after twoSum. When current equals the next, then skip current.  
```java
public class Solution {
	public ArrayList<ArrayList<Integer>> threeSum(int[] nums){
	    ArrayList<ArrayList<Integer>> res = new ArrayList<ArrayList<Integer>>();
	    if(nums==null || nums.length<=2){
	        return res;
	    }
	    Arrays.sort(nums);
	    for(int i=nums.length-1;i>=2;i--){
	        if(i<nums.length-1 && nums[i]==nums[i+1]){
	        	continue;
	        }
	         ArrayList<ArrayList<Integer>> curRes = twoSum(nums,i-1,-nums[i]);
	         for(int j=0;j<curRes.size();j++){
	             curRes.get(j).add(nums[i]);
	         }
	         res.addAll(curRes);
	    }
	    return res;
	}
	private ArrayList<ArrayList<Integer>> twoSum(int[] nums, int end,int target){
	    ArrayList<ArrayList<Integer>> res = new ArrayList<ArrayList<Integer>>();
	    if(nums==null || nums.length<=1)
	        return res;
	    int l = 0;
	    int r = end;
	    while(l<r){
	        if(nums[l]+nums[r]==target){
	            ArrayList<Integer> item = new ArrayList<Integer>();
	            item.add(nums[l]);
	            item.add(nums[r]);
	            res.add(item);
	            do {
	                l++;
	            }while(l<r&&nums[l]==nums[l-1]);
	            do {
	                r--;
	            }while(l<r&&nums[r]==nums[r+1]);
	        }
	        else if(nums[l]+nums[r]>target){
	            r--;
	        }
	        else{
	            l++;
	        }
	    }
	    return res;
	}
}
```
#### HashSet to remove duplication
Create a data structure, and overwrite the equals and hash method.
```java
public class Solution {
	public List<List<Integer>> threeSum(int[] nums) {
		HashSet<Triple> set = new HashSet<Triple>();
		List<List<Integer>> res = new ArrayList<List<Integer>>();
		Arrays.sort(nums);
		for (int i = 0; i < nums.length; i++) {
			int target = 0 - nums[i];
			twoSum(set, target, nums, i);
		}
		List<Integer> list;
		for (Triple t : set) {
			list = new ArrayList<Integer>();
			list.add(t.x);
			list.add(t.y);
			list.add(t.z);
			res.add(list);
		}
		return res;
	}
	void twoSum(Set<Triple> set, int target, int[] nums, int start) {
		int i = start + 1, j = nums.length - 1;
		while (i < j) {
			if (nums[i] + nums[j] > target) {
				j--;
			} else if (nums[i] + nums[j] < target) {
				i++;
			} else {
				set.add(new Triple(-target, nums[i], nums[j]));
				i++;
				j--;
			}
		}
	}
}
class Triple {
	int x;
	int y;
	int z;
	Triple(int x, int y, int z) {
		int[] sorted = {x, y, z};
		Arrays.sort(sorted);
		this.x = sorted[0];
		this.y = sorted[1];
		this.z = sorted[2];
	}
	@Override
	public boolean equals(Object obj) {
		if (this == obj) {
			return true;
		}
		if (obj.getClass() != this.getClass()) {
			return false;
		}
		Triple other = (Triple) obj;
		return x == other.x && y == other.y && z == other.z;
	}
	@Override
	public int hashCode() {
		return x * 31 * 31 + y * 31 + z;
	}
}
```
### [back](medium)