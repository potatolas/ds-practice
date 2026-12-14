# Day 3 review

## Lessons

- **Valid Palindrome:** Compare characters in the original string for O(n) time and O(1) extra space. Each pointer moves only inward, so nested skip loops remain linear.
- **Pointer boundaries:** Guard character access while skipping. When pointers meet or cross, all required pairs have matched; punctuation-only input is a palindrome.
- **3Sum:** Enforce a canonical triplet order to avoid duplicates, and check frequencies when values repeat. Calculate complements from the same values used in the returned triplet.
- **3Sum without sorting:** Indices in a deduplicated array can define a consistent triplet order even when values are unsorted. Keep the frequency Map separate from the unique-value index Map; frequencies ensure enough distinct input elements exist. This version takes O(n + u²) expected time and O(u) auxiliary space for u distinct values.
- **Complexity:** The pair/Map 3Sum solution takes O(n²) expected time and O(n) auxiliary space; returned triplets can require O(n²) space.

- **Sorted two-pointer alternative:** Fix one value in ascending order; move the left pointer for a negative sum and the right pointer for a positive sum. After a match, skip repeated pair values; skip repeated fixed values too. O(n²) time, O(1) scan state plus sorting workspace excluding output. Reviewed by walkthrough on 14 December; not independently implemented.

## Notable mistakes

- Reassigned a string and pointer variables declared with `const`. Use `let` for bindings that change.
- Checked for out-of-bounds characters after calling the character helper, and treated exhausting punctuation as failure. Guard access first and recognize completion as success. The 14 December retry repeated the late-check issue; punctuation-only input exposed it.
- Excluded digit 0 from the alphanumeric range on retry. Include all digits 0–9; test `0P` and `10`.
- Allowed duplicate triplets and combinations needing more copies than the input contained. Ordering and frequency checks resolve both. On the 14 December retry, counting from deduplicated values lost multiplicities: build counts from original nums, and unique-value ordering from uniqueNums.
- Mixed indices from the original sorted array with the deduplicated array. Keep complement calculations and emitted values in the same array.
- Used `<= length` for array traversal. Valid indices end at `length - 1`.

**Next time:** Dry-run punctuation-only input and repeated values, checking pointer bounds, available counts, and triplet sums before submitting.
