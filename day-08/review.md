# Day 8 review

## Lessons

- **Daily Temperatures:** Keep unresolved day indices in a stack with non-increasing temperatures. A warmer day resolves entries from the top; the answer is the difference between indices. Each index is pushed once and popped at most once: O(n) time and O(n) space.
- **Decode String:** At an opening bracket, save the current prefix and repeat count, then start an inner group. At a closing bracket, restore the prefix and append the repeated inner string. Accumulate multi-digit counts with count * 10 + digit. Plain letters occur once; JavaScript uses string.repeat(count).
- **Complexity:** Decoding must account for expanded strings and intermediate copies. With encoded length n, output length L and nesting depth d, a conservative copying-model bound is O(n + dL) time and O(L + d) space.

## Notable mistakes

- Daily Temperatures read the stack top after popping the last entry. Check stack.length before accessing the top in the loop condition.
- Decode String initialized the upper digit bound using "0" rather than "9"; dry-running a digit would expose the classification failure.
- Daily Temperatures needed the topic cue; Decode String needed a hint about saving outer state. Revisit both from a blank Doc on their scheduled retry dates.

**Next time:** State what each stack entry represents, then dry-run an emptying stack, nested groups and a multi-digit count before submitting.
