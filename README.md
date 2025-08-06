## 🔢 Find Frequency of an Element in an Array

This C++ program defines a function to **find the frequency of a specific element `x`** in a given vector (array) of integers.
---

### ✅ Problem Statement

Given:

* A vector of integers `arr`
* An integer `x`

Return the **number of times `x` appears** in the array.

---

### 🧠 Approach

* Use a `map<int, int>` to store the frequency of each element.
* Traverse the vector once to populate the map.
* Return the frequency of the given element `x` using `mpp[x]`.

This approach ensures a time complexity of **O(n log n)** due to the use of `map` (balanced binary tree).

---

### 🚀 Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
  public:
    int findFrequency(vector<int> arr, int x) {
        map<int, int> mpp;
        for (int it : arr) {
            mpp[it]++;
        }
        return mpp[x];  // Returns 0 if x not found
    }
};
```

---

### 🧪 Example

```cpp
vector<int> arr = {1, 2, 2, 3, 3, 3};
int x = 2;

Solution obj;
int freq = obj.findFrequency(arr, x);
cout << "Frequency of " << x << " is: " << freq << endl;
```

**Output:**

```
Frequency of 2 is: 2
```
### ⏱️ Time & Space Complexity

| Operation | Complexity |
| --------- | ---------- |
| Time      | O(n log n) |
| Space     | O(n)       |

