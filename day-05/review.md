# Day 5 review

## Lessons

- **Maximum Average Subarray I:** Maintain the sum of exactly k elements. Each shift subtracts the outgoing value and adds the incoming value: O(n) time and O(1) auxiliary space. Initializing from the first actual window handles all-negative input.
- **Longest Substring Without Repeating Characters:** Keep a Set for the unique characters in the current window. Remove characters from the left until the incoming character has no old copy, add it, then measure the valid window.
- **Complexity:** Both pointers move only forward, so nested shrinking loops still take O(n) total time. Set space is O(min(n, A)) for alphabet size A, or O(1) for a fixed alphabet.

## Notable mistakes

- Updated the longest length before restoring uniqueness, counting invalid windows. Measure after duplicate removal and insertion.
- Initialized longest to 2 even though only s[0] had been processed. Initialize to 1 after handling empty/single-character input.
- Assumed the alphabet had only 26 characters. Constraints also allow uppercase letters, digits, symbols, and spaces; state the alphabet assumption explicitly.

- On the 17 December retry, independently recovered the correct window logic and O(n) time / O(n) space upper bound in 3 minutes. Corrected `l <= s` to `r < s.length` after a review prompt; trace the outer loop condition before submitting.

**Next time:** State what the window contains, restore its invariant before measuring, and test empty input, repeated characters, and all-negative windows.
