# Google SWE interview preparation plan

This file is Nicholas's 30-day plan and progress tracker for Google SWE interview preparation. It contains the coaching routine, current state, next action, and links to daily session logs so any agent can continue without the prior chat or Word checklist.

## Current state

- Planned start: 9 December 2026 (SGT). Last updated: 17 December 2026 (SGT).
- Progress: Days 1–8 complete, including resources. Day 9 Q1/Q2 complete: 3/5-minute independent attempts, with execution corrections during review.
- Next action: Confirm Day 9 Big-O Cheat Sheet reading (5 min): array access and common sorting costs. Both retries due 17 December reviewed.
- Retries: Permutation in String pending 18 December; Daily Temperatures 19 December; Decode String and Boats reasoning/complexity follow-up 20 December. See [scheduled retries](RETRY.md#scheduled).
- Latest activity: Rotated-array minimum debrief saved in [Day 9 log](session-logs/day-09.md); no Day 9 retries per Nicholas’s request. Keep topic labels visible per Nicholas's preference.
- Interview language: JavaScript.
- Interview date and system-design scope: Unconfirmed. Month-two priorities: choose after mixed mocks.

## Instructions for the next agent

- Follow [AGENTS.md](AGENTS.md) for coaching, selective reading, and checkpoint updates. Reuse context already loaded in this session.
- Read only **Current state** at session start; before choosing practice, load the relevant day under **30-day checklist** and **Scheduled** in RETRY.md. Use heading searches and bounded reads rather than printing whole files.
- Load **Interview format and practice routine** once when beginning practice if not already in context. Use the planned questions; for a requested unseen mock, substitute an unfamiliar medium if Nicholas knows the scheduled question, and log the substitution.
- For a new day, the checklist and Current state normally suffice. For a retry or unfinished review, read the relevant problem's latest entries in its original day's log. Consult older entries only to resolve gaps or contradictions. Do not choose progress from the calendar.
- Keep Current state short (about 150 words): current progress, active exercise, next action, retry pointer, and latest-activity link. Keep detailed outcomes in session logs, not a growing progress paragraph.

To resume in another agent:

> Read Current state in PREP_PLAN.md, then load only the checklist, pending retries, and exercise history needed for my next practice. Coach one question at a time and save progress after the debrief.

## Interview format and practice routine

Nicholas has roughly two months to prepare. Month one is for breadth. Month two is for depth on the two most frequent gaps. The early Coursera Algorithms I modules felt familiar, so use short selections after practice exposes a gap and keep most of the time for coding.

Anita's recruiter email and SWE prep PDF describe a target of **two DS&A questions in a 45-minute phone session**, about **20 minutes per medium**. Write runnable code in a blank Google Doc, with no IDE, autocomplete, or compiler during the timed attempt. Clarify assumptions, explain and compare approaches, state time and space complexity, write the code, and dry-run ordinary and boundary cases. A useful 20-minute split is about 2 minutes to clarify, 8 to choose an approach, 5 to code, and 5 to test. If optimization is taking too long, commit to a correct approach and leave time to implement and test.

- **Daily practice:** Give an easy warm-up 10–15 minutes and a medium about 20. Try the problem before topic-specific reading. Read the recruiter guide and watch format videos before practice when useful. Submit the code as originally written after time is up.
- **Review:** Log time, hints, result, and the first bottleneck. If a problem needed a hint or ran over, reattempt it from a blank Doc after two or three days. If the approach was unfamiliar, use the assigned reading and solve a fresh variation later.
- **Mocks:** Aim for a baseline mixed mock by the end of Week 2. Days 29 and 30 are 45-minute mixed mocks. ChatGPT Voice is the preferred substitute for a live interviewer. Typed practice with Codex is fine for everyday sessions and can also be used for a mock. Keep your own timer, code in the Doc, and share the code for feedback after the dry run. Ask for feedback on reasoning, code, complexity, testing, communication, and time management.
- **Other rounds:** Rehearse two CV project walkthroughs and prepare a few behavioral examples. Add system design if Anita confirms it is in the loop.

The recruiter PDF is split across Days 1 and 2 and revisited before the final mocks. Its skills and pacing are summarized above in case the linked attachment is inaccessible on another machine.

## Session log

Detailed entries live in `session-logs/day-XX.md`, one file per practice day. This index is for lookup, not mandatory reading. Read only entries relevant to a retry, unfinished review, or missing context; the numerically latest day is not necessarily the latest activity.

- [Day 1 — 9 December 2026 (SGT)](session-logs/day-01.md)
- [Day 2 — 10 December 2026 (SGT)](session-logs/day-02.md)
- [Day 3 — 11 December 2026 (SGT)](session-logs/day-03.md)
- [Day 4 — 14 December 2026 (SGT)](session-logs/day-04.md)
- [Day 5 — 14 December 2026 (SGT)](session-logs/day-05.md)
- [Day 6 — 15 December 2026 (SGT)](session-logs/day-06.md)
- [Day 7 — 15 December 2026 (SGT)](session-logs/day-07.md)
- [Day 8 — 16 December 2026 (SGT)](session-logs/day-08.md)
- [Day 9 — 17 December 2026 (SGT)](session-logs/day-09.md)

At a completed debrief, retry status change, day completion, or explicit save request, append a dated entry to the corresponding day's file, creating it and adding a link here if needed. Consolidate intermediate corrections into that checkpoint entry. Keep retries in the original practice day's file and use the actual retry date (SGT). Preserve existing entries and use this format:

- YYYY-MM-DD (SGT) | Day and problem | Time | Independent / hinted / unfinished | Tests or result | Main bottleneck | Retry date or next action

## 30-day checklist

Two questions and one recruiter-supplied resource per day. An easy warm-up is marked **Easy**. The other questions are **Medium**. Mock questions below are the scheduled set and can be replaced with unseen problems.

### Day 1 — Arrays and hash maps — Complete

- [x] Q1 · **Easy** · [Two Sum](https://leetcode.com/problems/two-sum/) · Independent approach; Map API corrected after feedback. Revised code passed five local cases; complexity debrief complete.
- [x] Q2 · **Medium** · [Group Anagrams](https://leetcode.com/problems/group-anagrams/) · Independent approach; runtime errors corrected after feedback. Revised file passed seven cases; complexity debrief complete; attempt approximately 10 minutes.
- [x] Reading or video · [Recruiter’s SWE prep guide](https://chatgpt.com/library?file_id=libfile_276710ea95bc8191b4f58a52f4238b55&account_id=8c0946ee-7715-472a-acf8-7f11c619700d) · Read pp. 1–2. Mark the coding and communication criteria. (10 min)

### Day 2 — Arrays and prefix sums — Complete

- [x] Q1 · **Medium** · [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) · Independent prefix/suffix approach; approximately 5 minutes. Loop-start typo corrected; revised file passed seven cases. O(n) time and O(n) space debrief complete; no retry scheduled.
- [x] Q2 · **Medium** · [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) · Independent O(n²) approach; O(1) space revision with coaching passed eight cases. O(n) prefix-sum/frequency-map walkthrough required after a hint; initial conceptual debrief complete. Retry scheduled for 13 December completed on 14 December 2026 (SGT): 10-minute independent optimized algorithm, execution fixes guided in review; final code passed 27,336 cases, O(n) expected time / O(n) space and query-before-insert debrief complete. No further retry scheduled; original attempt duration unreported.
- [x] Reading or video · [Recruiter’s SWE prep guide](https://chatgpt.com/library?file_id=libfile_276710ea95bc8191b4f58a52f4238b55&account_id=8c0946ee-7715-472a-acf8-7f11c619700d) · Read pp. 3–4. Note the 20-minute pacing and mock format. Completion confirmed by Nicholas's request to log Day 2 complete after the reading check; actual reading time unreported.

### Day 3 — Two pointers — Complete

- [x] Q1 · **Easy** · [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) · 8-minute initial attempt; independent algorithm and correct O(n) time / O(n) space analysis. O(n)-time / O(1)-space `main2` passed 13 cases after boundary hints and a supplied loop walkthrough. Retry attempted/reviewed 14 December 2026 (SGT): independent O(1)-space approach, guided boundary and digit-range fixes; final code passed 28,638 comparisons, complexity debrief complete. Follow-up cancelled at Nicholas’s request; no further retry scheduled. Retry took 10 minutes excluding review (user reported).
- [x] Q2 · **Medium** · [3Sum](https://leetcode.com/problems/3sum/) · Independent pair/Map approach; guided corrections for duplicates, multiplicity, and array consistency. Final code passed 3,398 reference comparisons; O(n²) time and O(n) auxiliary space, O(n²) including worst-case output. Initial attempt approximately 20 minutes excluding review. Retry completed/reviewed 14 December 2026 (SGT): independent unique-value/index-order algorithm with guided count-construction fix, 19,504 reference comparisons passed. O(n + u²) expected time / O(u) auxiliary space; retry took 10 minutes excluding review (user reported), no further retry scheduled.
- [x] Reading or video · [Google’s coding prep video](https://youtu.be/6ZZX9iIgFoo) · Full video watched; completion confirmed by Nicholas on 11 December 2026 (SGT). Actual viewing time unreported.

### Day 4 — Two pointers — Complete

- [x] Q1 · **Medium** · [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) · Independent two-pointer approach; running-maximum update corrected after a focused review question. Revised code passed 21,843 cases; discard argument and O(n) time / O(1) auxiliary space debrief complete. Initial attempt 5 minutes excluding review (user reported); no retry scheduled.
- [x] Q2 · **Medium** · [Boats to Save People](https://leetcode.com/problems/boats-to-save-people/) · Sorting/heaviest-person hint; guided fixes for singleton handling, two-person capacity, and pointer/sort consistency. Final algorithm passed 3,000 cases. O(n log n) time debrief complete; O(1) explicit auxiliary state plus engine-dependent sort workspace. Initial attempt approximately 20 minutes excluding review (user reported); retry 17 December 2026 (SGT).
- [x] Reading or video · [Big-O Cheat Sheet](https://www.bigocheatsheet.com/) · Array operations and sorting costs reviewed; completion confirmed by Nicholas on 14 December 2026 (SGT). Actual reading time unreported.

### Day 5 — Sliding windows — Complete

- [x] Q1 · **Easy** · [Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/) · Independent sliding-window solution passed 112,309 cases. Window-update reasoning and O(n) time / O(1) auxiliary space debrief complete. Attempt took 5 minutes (user reported); no retry scheduled.
- [x] Q2 · **Medium** · [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) · Approximately 10 minutes excluding review; independent Set/window approach with guided fixes to return, measuring only a valid window, and initialization. Final code passed 19,539 cases. O(n) time; O(min(n, A)) auxiliary space, constant for fixed alphabet. Retry 17 December 2026 (SGT).
- [x] Reading or video · [Google’s coding prep video](https://youtu.be/6ZZX9iIgFoo) · Segment 1:30–3:17 completed; confirmed by Nicholas on 14 December 2026 (SGT). Actual viewing time unreported.

### Day 6 — Sliding windows — Complete

- [x] Q1 · **Medium** · [Permutation in String](https://leetcode.com/problems/permutation-in-string/) · Approximately 15 minutes excluding review; independent frequency-window approach with guided helper-return and outgoing-index fixes. Final code passed 43,565 comparisons. O(a + b) time debrief complete; fixed count arrays use O(1), temporary slice may use O(min(a,b)) space. Retry 18 December 2026 (SGT).
- [x] Q2 · **Medium** · [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) · 20 minutes excluding review; independent frequency-window algorithm, setup omissions corrected after review. Final function passed 24,609 cases. Replacement formula and O(n) time / O(1) auxiliary space debrief complete. No retry at Nicholas’s request.
- [x] Reading or video · [Google’s coding walkthrough](https://youtu.be/Ti5vfu9arXQ) · Segment 0:00–7:00 completed; confirmed by Nicholas on 15 December 2026 (SGT). Actual viewing time unreported.

### Day 7 — Stacks — Complete

- [x] Q1 · **Easy** · [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) · Independent 5-minute attempt; no corrections needed, passed 55,989 cases. LIFO reasoning and O(n) time / O(n) worst-case auxiliary space debrief complete; no retry scheduled.
- [x] Q2 · **Medium** · [Min Stack](https://leetcode.com/problems/min-stack/) · Independent 5-minute design; indexing and zero-fallback fixes guided in review. Final class passed 29,702 state checks. State-history reasoning, O(n) space, O(1) top/getMin and amortized O(1) array push/pop debrief complete. No retry, agreed with Nicholas.
- [x] Reading or video · [Algorithms I](https://www.coursera.org/learn/algorithms-part1) · Stack operations and usage reviewed; confirmed by Nicholas on 15 December 2026 (SGT). Actual reading time unreported.

### Day 8 — Stacks — Complete

- [x] Q1 · **Medium** · [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/)
- [x] Q2 · **Medium** · [Decode String](https://leetcode.com/problems/decode-string/)
- [x] Reading or video · [Algorithms I](https://www.coursera.org/learn/algorithms-part1) · Continue Stacks and Queues. Compare array and linked implementations. (10 min)

### Day 9 — Binary search

- [x] Q1 · **Easy** · [Binary Search](https://leetcode.com/problems/binary-search/)
- [x] Q2 · **Medium** · [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)
- [ ] Reading or video · [Big-O Cheat Sheet](https://www.bigocheatsheet.com/) · Review array access and compare common sorting costs. (5 min)

### Day 10 — Binary search

- [ ] Q1 · **Medium** · [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/)
- [ ] Q2 · **Medium** · [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/)
- [ ] Reading or video · [Google’s technical interview video](https://youtu.be/we7ba0slWrc) · Watch 6:12–7:30 on problem-solving approaches. (2 min)

### Day 11 — Linked lists

- [ ] Q1 · **Easy** · [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)
- [ ] Q2 · **Medium** · [Reorder List](https://leetcode.com/problems/reorder-list/)
- [ ] Reading or video · [Algorithms I](https://www.coursera.org/learn/algorithms-part1) · In Stacks and Queues, review how a linked structure updates its pointers. (10 min)

### Day 12 — Linked lists

- [ ] Q1 · **Medium** · [Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)
- [ ] Q2 · **Medium** · [Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/)
- [ ] Reading or video · [Big-O Cheat Sheet](https://www.bigocheatsheet.com/) · Compare linked-list and array access, search, and insertion. (5 min)

### Day 13 — Tree DFS

- [ ] Q1 · **Easy** · [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)
- [ ] Q2 · **Medium** · [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/)
- [ ] Reading or video · [MIT 6.006, lecture 3](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2008/pages/lecture-notes/) · Skim the binary search tree sections and note the ordering invariant. (12 min)

### Day 14 — Tree DFS

- [ ] Q1 · **Medium** · [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/)
- [ ] Q2 · **Medium** · [Path Sum II](https://leetcode.com/problems/path-sum-ii/)
- [ ] Reading or video · [Google’s technical interview video](https://youtu.be/we7ba0slWrc) · Watch 2:48–5:10. Listen for the advice on recursion. (3 min)

### Day 15 — Tree BFS and queues

- [ ] Q1 · **Easy** · [Average of Levels in Binary Tree](https://leetcode.com/problems/average-of-levels-in-binary-tree/)
- [ ] Q2 · **Medium** · [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)
- [ ] Reading or video · [Algorithms I](https://www.coursera.org/learn/algorithms-part1) · In Stacks and Queues, review the queue material. (10 min)

### Day 16 — Grid traversal

- [ ] Q1 · **Easy** · [Flood Fill](https://leetcode.com/problems/flood-fill/)
- [ ] Q2 · **Medium** · [Number of Islands](https://leetcode.com/problems/number-of-islands/)
- [ ] Reading or video · [MIT 6.006, lecture 13](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2008/pages/lecture-notes/) · Read the breadth-first search portion and trace one example. (15 min)

### Day 17 — Graph and grid traversal

- [ ] Q1 · **Medium** · [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)
- [ ] Q2 · **Medium** · [Clone Graph](https://leetcode.com/problems/clone-graph/)
- [ ] Reading or video · [MIT 6.006, lecture 13](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2008/pages/lecture-notes/) · Continue with depth-first search. Trace how visited nodes are tracked. (15 min)

### Day 18 — Directed graphs

- [ ] Q1 · **Easy** · [Find the Town Judge](https://leetcode.com/problems/find-the-town-judge/)
- [ ] Q2 · **Medium** · [Course Schedule](https://leetcode.com/problems/course-schedule/)
- [ ] Reading or video · [MIT 6.006, lecture 14](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2008/pages/lecture-notes/) · Read the topological sort portion and trace a small dependency graph. (12 min)

### Day 19 — Union-find

- [ ] Q1 · **Easy** · [Find if Path Exists in Graph](https://leetcode.com/problems/find-if-path-exists-in-graph/)
- [ ] Q2 · **Medium** · [Redundant Connection](https://leetcode.com/problems/redundant-connection/)
- [ ] Reading or video · [Algorithms I](https://www.coursera.org/learn/algorithms-part1) · In Union–Find, focus on Quick-Union Improvements. (15 min)

### Day 20 — Heaps

- [ ] Q1 · **Easy** · [Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/)
- [ ] Q2 · **Medium** · [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/)
- [ ] Reading or video · [Algorithms I](https://www.coursera.org/learn/algorithms-part1) · In Priority Queues, review the priority queue API and binary heaps. (15 min)

### Day 21 — Heaps and top-k

- [ ] Q1 · **Medium** · [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/)
- [ ] Q2 · **Medium** · [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
- [ ] Reading or video · [MIT 6.006, lecture 8](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2008/pages/lecture-notes/) · Review heap insertion and removal. Trace one operation by hand. (10 min)

### Day 22 — Backtracking

- [ ] Q1 · **Easy** · [Sum of All Subset XOR Totals](https://leetcode.com/problems/sum-of-all-subset-xor-totals/)
- [ ] Q2 · **Medium** · [Subsets](https://leetcode.com/problems/subsets/)
- [ ] Reading or video · [Google’s coding walkthrough](https://youtu.be/Ti5vfu9arXQ) · Watch 7:00–12:40. Follow how the recursive approach is developed. (6 min)

### Day 23 — Backtracking

- [ ] Q1 · **Medium** · [Combination Sum](https://leetcode.com/problems/combination-sum/)
- [ ] Q2 · **Medium** · [Word Search](https://leetcode.com/problems/word-search/)
- [ ] Reading or video · [Google’s technical interview video](https://youtu.be/we7ba0slWrc) · Watch 4:26–5:10. Revisit graphs and recursion before coding. (2 min)

### Day 24 — 1D dynamic programming

- [ ] Q1 · **Easy** · [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/)
- [ ] Q2 · **Medium** · [House Robber](https://leetcode.com/problems/house-robber/)
- [ ] Reading or video · [MIT 6.006, lecture 19](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2008/pages/lecture-notes/) · Read the memoization and Fibonacci portion. (15 min)

### Day 25 — 1D dynamic programming

- [ ] Q1 · **Medium** · [Coin Change](https://leetcode.com/problems/coin-change/)
- [ ] Q2 · **Medium** · [Decode Ways](https://leetcode.com/problems/decode-ways/)
- [ ] Reading or video · [Google’s coding walkthrough](https://youtu.be/Ti5vfu9arXQ) · Watch 12:40–25:27. Follow the DP solution through implementation. (13 min)

### Day 26 — 2D dynamic programming

- [ ] Q1 · **Easy** · [Pascal's Triangle](https://leetcode.com/problems/pascals-triangle/)
- [ ] Q2 · **Medium** · [Unique Paths](https://leetcode.com/problems/unique-paths/)
- [ ] Reading or video · [MIT 6.006, lecture 20](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2008/pages/lecture-notes/) · Read the longest common subsequence portion. Identify the two state dimensions. (15 min)

### Day 27 — Prefixes and tries

- [ ] Q1 · **Easy** · [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/)
- [ ] Q2 · **Medium** · [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/)
- [ ] Reading or video · [Algorithms II](https://www.coursera.org/learn/algorithms-part2) · In Tries, review how keys are stored and how prefix lookup works. (15 min)

### Day 28 — Intervals

- [ ] Q1 · **Easy** · [Teemo Attacking](https://leetcode.com/problems/teemo-attacking/)
- [ ] Q2 · **Medium** · [Merge Intervals](https://leetcode.com/problems/merge-intervals/)
- [ ] Reading or video · [Google’s leadership prep video](https://youtu.be/2Cr3-et4xkI) · Watch the full video. Outline one example of handling ambiguity. (10 min)

### Day 29 — Mixed mock 1

- [ ] Q1 · **Medium** · [Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/)
- [ ] Q2 · **Medium** · [Accounts Merge](https://leetcode.com/problems/accounts-merge/)
- [ ] Reading or video · [Recruiter’s SWE prep guide](https://chatgpt.com/library?file_id=libfile_276710ea95bc8191b4f58a52f4238b55&account_id=8c0946ee-7715-472a-acf8-7f11c619700d) · Revisit p. 3 before your mock and keep the timer visible. (5 min)

### Day 30 — Mixed mock 2

- [ ] Q1 · **Medium** · [Capacity to Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/)
- [ ] Q2 · **Medium** · [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/)
- [ ] Reading or video · [Recruiter’s SWE prep guide](https://chatgpt.com/library?file_id=libfile_276710ea95bc8191b4f58a52f4238b55&account_id=8c0946ee-7715-472a-acf8-7f11c619700d) · Revisit p. 4. Compare both mocks and pick two priorities for month two. (5 min)

