# Day 4 review

## Lessons

- **Container With Most Water:** Discard the shorter line: keeping it while reducing width cannot improve the area. Each pointer moves inward at most n times overall: O(n) time and O(1) auxiliary space.
- **Boats to Save People:** Each boat allows at most two people and total weight at most the limit. If the heaviest cannot share with the lightest remaining person, they cannot share with anyone and must go alone.
- **Safe pairing:** If the heaviest and lightest fit, an optimal arrangement can be rearranged to pair them without adding boats. From pairs (heaviest, A) and (lightest, B), use (heaviest, lightest) and (A, B): A + B <= A + heaviest <= limit. Solo-person cases also preserve or reduce the boat count.
- **Complexity:** Sorting plus a linear scan gives O(n log n + n) = O(n log n) time under the usual comparison-sort assumption. JavaScript sort() mutates and returns the same array; assigning its result creates no copy. Explicit auxiliary state is O(1); internal sorting workspace depends on the engine.

## Notable mistakes

- Missed the two-person capacity constraint; enforce both the passenger count and weight limit.
- Used l < r and skipped a remaining singleton; l <= r allows the final person to be processed.
- Dry-ran ascending weights while the code sorted descending; with the final ascending order, l identifies the lightest and r the heaviest remaining person.
- On the 17 December retry, code was independently correct in 3 minutes; pairing proof and sorting complexity still needed guidance.
- Initially described sorting as O(log n) and sortedPeople as a new O(n) array; corrected the sorting bound and reference semantics above.

**Next time:** Include sorting in complexity and explain why a feasible lightest/heaviest pairing preserves an optimal boat count.
