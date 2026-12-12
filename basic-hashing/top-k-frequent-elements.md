# 347. Top K Frequent Elements

**Platform:** LeetCode / GFG equivalent

**Topic:** Basic Hashing

**Links:** [LeetCode](https://leetcode.com/problems/top-k-frequent-elements/description/) · [GFG](https://www.geeksforgeeks.org/problems/most-frequent-element-in-an-array/1)

## 1. Problem Statement

Return `k` elements with the highest frequencies. The GFG version asks for the most frequent element; the same frequency-map idea applies.

## 2. Example

`nums = [1, 1, 1, 2, 2, 3], k = 2` → `[1, 2]`.

## 3. My Approach

Build a `HashMap`/`Map` containing each number's frequency. Repeat `k` times: scan the remaining map for the maximum frequency, store that number, and delete it so it cannot be selected again. This is the original selection approach supplied.

## 4. Java Solution

```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> freqMap = new HashMap<>();
        for (int num : nums) {
            freqMap.put(num, freqMap.getOrDefault(num, 0) + 1);
        }
        int[] ans = new int[k];
        for (int i = 0; i < k; i++) {
            int maxFreq = 0, maxNum = 0;
            for (int key : freqMap.keySet()) {
                if (freqMap.get(key) >= maxFreq) {
                    maxFreq = freqMap.get(key);
                    maxNum = key;
                }
            }
            ans[i] = maxNum;
            freqMap.remove(maxNum);
        }
        return ans;
    }
}
```

## 5. JavaScript Solution

```javascript
var topKFrequent = function(nums, k) {
    let freqMap = new Map();
    for (let i = 0; i < nums.length; i++) {
        if (freqMap.get(nums[i])) freqMap.set(nums[i], freqMap.get(nums[i]) + 1);
        else freqMap.set(nums[i], 1);
    }

    let ans = [];
    for (let i = 0; i < k; i++) {
        let maxFreq = 0, maxNum = 0;
        for (const key of freqMap.keys()) {
            if (freqMap.get(key) > maxFreq) {
                maxFreq = freqMap.get(key);
                maxNum = key;
            }
        }
        ans[i] = maxNum;
        freqMap.delete(maxNum);
    }
    return ans;
};
```

## 6. Dry Run

Frequencies are `{1:3, 2:2, 3:1}`. Pick `1`, delete it; then pick `2`, delete it.

## 7. Complexity Analysis

Let `u` be the number of unique values. Frequency construction is `O(n)`. Repeated scans cost `O(k·u)` time and `O(u)` space.

## 8. Revision Points

- Delete a selected key after each maximum scan.
- Equal-frequency tie order is not guaranteed by this approach.
- This is simpler than a heap/bucket solution but not optimal for large `k`.

