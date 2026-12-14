# Day 4 review

## Lessons

- **Container With Most Water:** Discard the shorter line: keeping it while reducing width cannot improve the area. Each pointer moves inward at most n times overall: O(n) time and O(1) auxiliary space.
- **Boats to Save People:** Each boat allows at most two people and total weight at most the limit. If the heaviest cannot share with the lightest remaining person, they cannot share with anyone and must go alone.
- **Complexity:** Sorting plus a linear scan gives O(n log n + n) = O(n log n) time under the usual comparison-sort assumption. JavaScript sort() mutates and returns the same array; assigning its result creates no copy. Explicit auxiliary state is O(1); internal sorting workspace depends on the engine.

## Notable mistakes

- Missed the two-person capacity constraint; enforce both the passenger count and weight limit.
- Used l < r and skipped a remaining singleton; l <= r allows the final person to be processed.
- Dry-ran ascending weights while the code sorted descending; with the final ascending order, l identifies the lightest and r the heaviest remaining person.
- Initially described sorting as O(log n) and sortedPeople as a new O(n) array; corrected the sorting bound and reference semantics above.

**Next time:** Restate every constraint, label pointer roles after sorting, and dry-run the actual sorted array plus a singleton before submitting.
