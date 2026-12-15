# Day 6 review

## Lessons

- **Permutation in String:** Matching all 26 letter counts proves two strings are permutations. Slide a fixed-length window by decrementing its outgoing character and incrementing its incoming character.
- **Window indices:** In the final implementation, i is the outgoing index and i + s1.length is the incoming index. Derive both from the window rather than mixing start-index conventions.
- **Longest Repeating Character Replacement:** Minimum replacements = window length minus its highest letter frequency. Keep that most frequent letter and replace the others; shrink while the cost exceeds k.
- **Complexity:** Permutation counting takes O(a + b) time for string lengths a and b; 26-count comparisons are constant work. Count arrays use O(1), while the temporary slice may allocate O(min(a,b)). Replacement takes O(n) time and O(1) space: pointers move monotonically and each maximum scan covers 26 counts.

## Notable mistakes

- Removed the wrong outgoing character when shifting the permutation window; aligned outgoing/incoming indices with the chosen loop convention.
- Assumed a longer s1 implied an O(1) return without implementing a length check. Analyze actual code; add an explicit early return to obtain that shortcut.
- Counted only the frequency arrays in space analysis and omitted the temporary substring from slice.
- Original replacement loop accessed s[r] after advancing beyond the last character. Insert at the start of each in-bounds iteration.

**Next time:** Dry-run the code as written, label outgoing/incoming indices, and include early returns and temporary allocations in complexity analysis.
