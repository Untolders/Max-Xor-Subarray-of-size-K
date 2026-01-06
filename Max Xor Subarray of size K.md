Given an array of integers arr[]  and a number k. Return the maximum xor of a subarray of size k.

Note: A subarray is a contiguous part of any given array.

Examples:
```
Input: arr[] = [2, 5, 8, 1, 1, 3], k = 3
Output: 15
Explanation: arr[0] ^ arr[1] ^ arr[2] = 15, which is maximum.
```
```
Input: arr[] = [1, 2, 4, 5, 6] , k = 2
Output: 6
Explanation: arr[1] ^ arr[2] = 6, which is maximum.
```
Constraints:
1 ≤ arr.size() ≤ 106
0 ≤ arr[i] ≤ 106
1 ≤ k ≤ arr.size()


```cpp
class Solution {
  public:
    int maxSubarrayXOR(vector<int>& arr, int k) {
         int n = arr.size(), ans = 0;
        for(int i = 0, x = 0; i < n; i++) {
            x ^= arr[i];
            if(i - k >= 0) x ^= arr[i - k];
            if(i >= k - 1) ans = max(ans, x);
        }
        return ans;
    }
};

```
