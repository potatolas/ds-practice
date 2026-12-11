# Day 1 review

## Lessons

- **Two Sum:** Check for the complement before storing the current element so the same index cannot be reused. Duplicate values are allowed.
- **Group Anagrams:** A 26-letter frequency count forms a shared key for anagrams. Separate counts with a delimiter to avoid ambiguous keys.
- **Complexity:** Two Sum takes O(n) expected time and O(n) space. Group Anagrams takes O(N(m + 26)) time, where N is the number of strings and m is the longest length. Space is O(N) when treating each 26-count key as fixed size; serialized counts technically grow with their digit lengths.

## Notable mistakes

- Used bracket properties on a `Map`. Use `get`, `set`, and `has`; `has` also avoids truthiness issues with an index of 0.
- Assumed Two Sum values were unique without checking the constraints. The submitted approach still handled duplicates.
- Used `Map.values(groups)`. The correct array result is `Array.from(groups.values())`.

**Next time:** Dry-run the code, checking Map methods, duplicate values, and empty strings before submitting.
