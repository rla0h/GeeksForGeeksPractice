## 01. Problem: MultiplyStrings

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/multiply-two-strings/1)

### Problem Description

**Task:** Given two numbers as strings s1 and s2. Calculate their Product.Note: The numbers can be negative and You are not allowed to use any built-in function or convert the strings to integers. There can be zeros in the begining of the numbers. You don't need to specify '+' sign in the begining of positive numbers.Examples:Input: s1 = "0033", s2 = "2"

#### Examples

##### Example 1

- **Output:**
```text
"0"Explanation: Anything multiplied by 0 is equal to 0.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(n + m)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-01 05:55:24
- **Status:** Correct
- **Marks:** 4

```cpp
#include <iostream>
#include <string>
#include <vector>
using namespace std;

class Solution {
public:
    string multiplyStrings(string &s1, string &s2) {
        int i = 0;
        int j = 0;

        // 1. 부호 확인
        bool negative = (s1[0] == '-') != (s2[0] == '-');

        if (s1[0] == '-') i++;
        if (s2[0] == '-') j++;

        // 2. 선행 0 제거
        while (i < s1.length() && s1[i] == '0')
            i++;

        while (j < s2.length() && s2[j] == '0')
            j++;

        if (i == s1.length() || j == s2.length())
            return "0";

        // 3. 순수 숫자 문자열 추출
        string a = s1.substr(i);
        string b = s2.substr(j);

        int n = a.length();
        int m = b.length();

        vector<int> result(n + m, 0);

        // 4. 자릿수 곱셈
        for (int x = n - 1; x >= 0; x--)
        {
            for (int y = m - 1; y >= 0; y--)
            {
                int mul = (a[x] - '0') * (b[y] - '0');
                int sum = mul + result[x + y + 1];

                result[x + y + 1] = sum % 10;
                result[x + y] += sum / 10;
            }
        }

        // 5. 결과 문자열 생성
        string answer = "";

        for (int digit : result)
        {
            if (answer.empty() && digit == 0)
                continue;

            answer += digit + '0';
        }

        // 6. 부호 적용
        if (negative)
            answer = "-" + answer;

        return answer;
    }
};
```

*Generated on: 2026. 12. 1. 오전 9:28:58*