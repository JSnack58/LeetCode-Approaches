# Intervals

## What Is It?
Interval problems represent ranges as `[start, end]` pairs (usually inclusive on both ends). The central operation in almost every interval problem is **sorting by start time**, after which a single linear pass can resolve overlaps.

Three key relationships between two intervals `[a, b]` and `[c, d]` (assuming a ≤ c):
1. **Disjoint**: `b < c` — they do not overlap
2. **Overlapping**: `b >= c` — they share at least one point
3. **Contained**: `c >= a and d <= b` — one is fully inside the other

## When to Use It
- Merging, inserting, or removing intervals from a set
- Finding the minimum number of intervals to remove/keep
- Scheduling problems (meeting rooms, employee free time)
- Range queries (smallest interval containing each query)

**LeetCode signal words:**
- "intervals", "ranges", "meetings", "schedules"
- "merge", "overlap", "non-overlapping"
- "minimum rooms", "free time"
- "insert interval", "remove interval"
- "sweep line", "events"

## Core Operations & Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Check if two intervals overlap | O(1) | O(1) | `a.start <= b.end and b.start <= a.end` |
| Merge two overlapping intervals | O(1) | O(1) | `[min(a,b).start, max(a,b).end]` |
| Merge all overlapping intervals | O(n log n) | O(n) | Sort by start, one linear pass |
| Insert interval into sorted list | O(n) | O(n) | Find overlap range, merge |
| Non-overlapping: min removals | O(n log n) | O(1) | Greedy: sort by end, keep greedy |
| Meeting rooms II (min rooms) | O(n log n) | O(n) | Min-heap of end times |
| Sweep line | O(n log n) | O(n) | Events sorted by time |

## Key Patterns / Variations

1. **Merge Overlapping Intervals** — Sort by start. Iterate: if current overlaps last merged, extend; else append. Overlap condition: `current.start <= last.end`.
2. **Insert Interval** — Find all intervals overlapping the new one (those with `end >= new.start` and `start <= new.end`), merge them all with the new interval, then reconstruct the list.
3. **Non-Overlapping Intervals (Greedy)** — Sort by **end time**. Greedily keep each interval with the earliest end time; skip intervals that overlap with the last kept. Equivalent to finding the maximum number of non-overlapping intervals.
4. **Meeting Rooms (detect overlap)** — Sort by start; if `intervals[i].start < intervals[i-1].end`, there is an overlap.
5. **Meeting Rooms II (count rooms)** — Use a min-heap of end times. For each meeting: if its start >= heap top, reuse that room (pop + push); otherwise push (new room). Result = heap size.
6. **Sweep Line** — Convert intervals to start/end events. Sort events by time (break ties: end before start for some problems). Process events to track active count, find gaps, etc.

## Common Mistakes & Gotchas

- Forgetting to **sort** the intervals before processing — nearly all interval algorithms require sorted input.
- Off-by-one: `[1,2]` and `[2,3]` — do they overlap? Problem-dependent: usually yes (touching counts), but read the problem carefully.
- When sorting for "non-overlapping intervals / minimum removals", sort by **end time** (not start time).
- In Meeting Rooms II, the heap condition is `heap[0] <= start` (<=, not <) — if a meeting ends exactly when the next starts, the room can be reused.
- When inserting an interval: collect all overlapping intervals including those fully contained, and fully containing the new interval.
- Sweep line tie-breaking: when a start and end have the same timestamp, process **end first** if you want non-overlapping counts; process **start first** for overlapping counts.
- `intervals[-1][1] = max(intervals[-1][1], end)` — always take the max of end times when merging (a contained interval could have a smaller end).

## LeetCode Problem List

| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 56 | Merge Intervals | Medium | Sort by start + linear merge | ☐ |
| 57 | Insert Interval | Medium | Find overlap range, merge with new | ☐ |
| 435 | Non-Overlapping Intervals | Medium | Greedy sort by end, count removals | ☐ |
| 252 | Meeting Rooms | Easy | Sort by start, check adjacent overlap | ☐ |
| 253 | Meeting Rooms II | Medium | Min-heap of end times | ☐ |
| 2276 | Minimum Interval to Include Each Query | Hard | Sort intervals + queries, min-heap | ☐ |
| 759 | Employee Free Time | Hard | Collect all intervals, merge, find gaps | ☐ |

## Related Topics
- **Sorting** — Every interval algorithm starts with a sort
- **Heap / Priority Queue** — Meeting rooms II, minimum interval queries
- **Greedy** — Non-overlapping intervals (activity selection)
- **Binary Search** — Finding insertion point or query matching in sorted interval lists
- **Sweep Line** — Generalises interval merge to handle arbitrary events

## References
- CLRS Chapter 16.1 — Activity-Selection Problem (greedy for non-overlapping intervals)
- "Introduction to Algorithms" Section on interval scheduling
