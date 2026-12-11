# Day 1 session log

Dates use Singapore time (SGT). Entries are chronological; later entries record corrections and the final outcome. Referenced project paths are relative to the project root.

- 2026-12-09 (SGT) | Day 1 Q1 — Two Sum (`day-01/two-sum.md`) | Approximately 5 minutes (user reported) | Independent; debrief in progress | Original code passed five local cases: ordinary pair, later pair, duplicate values, duplicate zeros, and negative values | Assumed values were unique; used object property access on a Map instead of its API | Finish complexity and Map API debrief, then Group Anagrams; no retry scheduled yet

- 2026-12-09 (SGT) | Day 1 Q1 — Two Sum debrief | Time not recorded | Independent approach; Map API corrected after review | Revised code uses get/set and an explicit index-zero check; passed the same five cases. Correctly stated O(n) expected time and O(n) space | Reviewed duplicate-value allowance and Map API usage | Next: Day 1 Q2 — Group Anagrams; no algorithm hint used or retry scheduled

- 2026-12-09 (SGT) | Day 1 Q2 — Group Anagrams (`day-01/group-anagrams.md`) | Approximately 10 minutes (user reported) | Independent approach; debrief in progress | Original throws ReferenceError for serialistString; correcting that exposes TypeError for Map.values. Applying both fixes in memory passed seven cases, including empty strings, duplicates, different frequencies, and multi-digit counts; user's file unchanged | Helper-name consistency and Map instance API/iterator conversion | User to correct runtime errors and explain complexity; elapsed time and retry need pending

- 2026-12-09 (SGT) | Day 1 Q2 — Group Anagrams debrief and revision | Attempt approximately 10 minutes (user reported); debrief not timed | Independent algorithm; runtime errors corrected after feedback | Revised file passed all seven local cases. User identified O(Nm) time and O(N) space under fixed-alphabet/key-size assumptions; discussed count initialization, join cost, and decimal key lengths | Implementation accuracy with helper names and Map API; no algorithm hint used | Next: Day 1 reading; attempt within the 20-minute target, no retry scheduled

- 2026-12-09 (SGT) | Day 1 completion — recruiter’s SWE prep guide pp. 1–2 | Reading time not reported | Reading completed (user confirmed) | All three Day 1 checklist items complete | Coding review noted Map API usage and helper-name accuracy | Next: Day 2 Q1 — Product of Array Except Self
