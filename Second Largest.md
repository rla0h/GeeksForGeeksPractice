## 01. Second Largest

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/second-largest3735/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given an array of positive integers arr[], return the second largest element from the array. If the second largest element doesn't exist then return -1.Note: The second largest element should not be equal to the largest element.Examples:Input: arr[] = [12, 35, 1, 10, 34, 1]

#### Examples

##### Example 1

- **Output:**
```text
-1
```
- **Explanation:** The largest element of the array is 10 and the second largest element does not exist.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 05:29:25
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int getSecondLargest(vector<int> &arr) {
        // code here
        int find_max = arr[0];
        int find_min = arr[0];
        for (auto i : arr)
        {
            find_max = std::max(i, find_max);
            find_min = std::min(i, find_min);
        }
        
        if (find_max == find_min)
        {
            return -1;
        }
        
        int find_secondmax = find_min;

        for (auto j : arr)
        {
            if (j == find_max)
            {
                continue;
            }
            
            find_secondmax = std::max(j, find_secondmax);
        }
        
        return find_secondmax;
    }
};
```

*Generated on: 2026. 12. 11. 오전 8:59:53*