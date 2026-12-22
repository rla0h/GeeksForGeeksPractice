## 01. Implement Lower Bound

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/implement-lower-bound/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given a sorted array arr[] (following 0-based indexing) and a number target, find the lower bound of the target in this given array. The lower bound of a number is defined as the smallest index in the sorted array where the element is greater than or equal to the given number. If all the elements in the given array are smaller than the target, the lower bound will be the length of the array. Examples :Input: arr[] = [2, 3, 7, 10, 11, 11, 25], target = 9

#### Examples

##### Example 1

- **Output:**
```text
7
```
- **Explanation:** As no element in arr[] is greater than 100, return the length of array.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-22 08:23:14
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int lowerBound(vector<int>& arr, int target) {
        // code here

        auto first = 0;
        auto end = static_cast<int>(arr.size());
        // arr[] = [2, 3, 7, 10, 11, 11, 25], target = 11
        while (first < end)
        {
            int mid = first + (end - first) / 2;

            if (arr[mid] < target) 
            {
                first = mid + 1;
            } 
            else 
            {
                end = mid;
            }
        }
        return first;
    }
};
```

*Generated on: 2026. 12. 22. 오전 11:53:48*