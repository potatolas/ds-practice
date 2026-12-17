# Retry tracker

All dates use Singapore time (SGT). Retry from a blank Doc without referring to the earlier solution; explain the approach, state complexity, and dry-run ordinary and boundary cases. Detailed results stay in the original practice day's session log.

## Scheduled

| Scheduled date (SGT) | Question | Focus | Status |
| --- | --- | --- | --- |
| 2026-12-18 | Day 6 Q1 — Permutation in String | Derive outgoing/incoming window indices independently; handle length mismatch explicitly and explain count matching, time, and slice allocation. [Session log](session-logs/day-06.md) | Pending |
| 2026-12-19 | Day 8 Q1 — Daily Temperatures | Derive unresolved-day stack reasoning; guard an empty stack before reading its top; explain push-once/pop-at-most-once O(n) time and O(n) space. [Session log](session-logs/day-08.md) | Pending |
| 2026-12-20 | Day 8 Q2 — Decode String | Save and restore outer prefix/count at brackets; parse multi-digit counts; dry-run nesting and plain suffixes; explain decoded-output and intermediate-copying costs. [Session log](session-logs/day-08.md) | Pending |
| 2026-12-20 | Day 4 Q2 — Boats to Save People follow-up | Blank-Doc reattempt with emphasis on explaining the safe pairing exchange and including sorting in time/space analysis. [Session log](session-logs/day-04.md) | Pending |

## Completed

| Completed date (SGT) | Question | Originally scheduled (SGT) | Outcome |
| --- | --- | --- | --- |
| 2026-12-14 | Day 2 Q2 — Subarray Sum Equals K | 2026-12-13 | 10-minute independent optimized algorithm; execution fixes guided in review. Final code passed 27,336 cases; O(n) expected time / O(n) auxiliary space and query-before-insert reasoning confirmed. No further retry scheduled. [Session log](session-logs/day-02.md) |
| 2026-12-14 | Day 3 Q1 — Valid Palindrome | 2026-12-14 | Attempt completed and reviewed in 10 minutes excluding review: independent O(1)-space approach; declaration/name fixes and guidance on safe skipping guards and digit 0. Final code passed 28,638 comparisons; O(n) time / O(1) auxiliary space confirmed. Follow-up for 2026-12-17 cancelled at Nicholas’s request on 2026-12-14; no further retry scheduled. [Session log](session-logs/day-03.md) |
| 2026-12-14 | Day 3 Q2 — 3Sum | 2026-12-14 | Independent unique-value/index-order algorithm; review guided Map target and counting from original nums. Final code passed 19,504 reference comparisons without duplicate triplets or mutation. Uniqueness reasoning confirmed; O(n + u²) expected time, O(u) auxiliary space excluding output. 10 minutes excluding review (user reported). Retry concluded after requested sorted two-pointer walkthrough; understanding confirmed, alternative not independently implemented. No further retry scheduled. [Session log](session-logs/day-03.md) |
| 2026-12-17 | Day 4 Q2 — Boats to Save People | 2026-12-17 | 3-minute independent correct code; no pre-submission help. Greedy pairing proof and O(n log n) sorting complexity needed review guidance. Follow-up scheduled 2026-12-20. [Session log](session-logs/day-04.md) |
| 2026-12-17 | Day 5 Q2 — Longest Substring Without Repeating Characters | 2026-12-17 | 3-minute independent sliding-window attempt; corrected outer-loop typo after review prompt. Final code reviewed as correct; O(n) time / O(n) space upper bound correctly stated. No further retry scheduled. [Session log](session-logs/day-05.md) |
| 2026-12-17 | Day 9 Q1 — Binary Search | 2026-12-19 | Retry cancelled at Nicholas’s explicit request on 2026-12-17; no retry attempt made. Original 3-minute independent attempt and midpoint correction remain recorded. [Session log](session-logs/day-09.md) |
