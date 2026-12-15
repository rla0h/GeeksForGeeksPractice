## 01. Sorted Insert Position

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/search-insert-position-of-k-in-a-sorted-array/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given a sorted array arr[] (0-index based) of distinct integers and an integer k, find the index of k if it is present in the arr[]. If not, return the index where k should be inserted to maintain the sorted order.Examples :Input: arr[] = [1, 3, 5, 6], k = 5

#### Examples

##### Example 1

- **Output:**
```text
1
```
- **Explanation:** The element 2 is not present in the array, but inserting it at index 1 will maintain the sorted order.Input: arr[] = [2, 6, 7, 10, 14], k = 15Output: 5Explanation: The element 15 is not present in the array, but inserting it after index 4 will maintain the sorted order.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-15 07:55:44
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
public:
    int searchInsertK(vector<int>& arr, int k) {
        int left = 0;
        int right = static_cast<int>(arr.size());

        while (left < right) {
            int mid = left + (right - left) / 2;

            if (arr[mid] < k) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }

        return left;
    }
};
```

*Generated on: 2026. 12. 15. 오전 11:48:13*