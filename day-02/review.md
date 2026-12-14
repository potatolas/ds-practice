# Day 2 review

## Lessons

- **Product of Array Except Self:** Multiply the product strictly before each index by the product strictly after it. Initialize the empty prefix/suffix product to 1. Independent approach took approximately 5 minutes; revised code passed seven cases. O(n) time and O(n) space with separate prefix, suffix, and output arrays.
- **Subarray Sum Equals K:** Each starting index needs only a running sum, reducing the original O(n²) table to O(1) auxiliary space while retaining O(n²) time. The running-sum revision passed eight cases, including negatives and zeros.
- **Faster counting:** If the current prefix sum is `sum`, an earlier prefix must equal `toSubtract = sum - k`, because `sum - earlierPrefix = k`. Every matching earlier prefix gives one valid subarray ending here. A frequency Map gives O(n) expected time and O(n) space.

## Notable mistakes

- Storing every interval sum used unnecessary space: at n = 20,000, the square table has 400 million entries. Check both memory and time against the constraints; the running-sum version still examines about 200 million subarrays at maximum size.
- Initially confused the target subarray sum with the prefix to remove. Subtract an earlier prefix from the current prefix to leave k; this gives `sum - k`, not `k - sum`.
- Clarified frequency-map meaning: key = prefix sum, value = number of occurrences. Look up `sum - k` before recording the current sum. Initialize with `new Map([[0, 1]])` so subarrays starting at index 0 count; the outer array contains key-value pairs. `?? 0` supplies zero when a key is absent.

- **Retry — 14 December:** Recovered the O(n) algorithm in 10 minutes; final revision passed 27,336 cases after execution fixes. A separate `sum === k` check can replace seeding the empty prefix, provided frequency matches are counted independently too. Query before inserting to avoid counting an empty subarray when k = 0.

**Next time:** Derive `currentPrefix - earlierPrefix = k`, describe the Map as counts of earlier prefixes, and dry-run repeated zero prefixes before submitting.
