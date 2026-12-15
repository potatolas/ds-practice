# Day 7 review

## Lessons

- **Valid Parentheses:** A closing bracket must match the most recently opened, still-unclosed bracket. A stack enforces this last-in, first-out order; it must be empty after processing the string. O(n) time and O(n) worst-case auxiliary space.
- **Early rejection:** Odd-length bracket strings cannot be valid. An explicit length check rejects them in O(1); worst-case bounds remain unchanged.
- **Min Stack:** Store the minimum at every stack depth alongside the values. Popping both arrays restores the previous value stack and its matching minimum. O(n) space; O(1) top/getMin and amortized O(1) array push/pop.

## Notable mistakes

- Added a minimum sentinel but read the wrong depth. Removing the sentinel and keeping the two arrays aligned simplified indexing.
- Used || Infinity for a missing previous minimum, which also replaced a valid minimum of 0. Use ?? Infinity so only null or undefined trigger the fallback.

**Next time:** State what each stack entry represents, keep stack depths aligned, and test duplicate minima and zero before submitting.
