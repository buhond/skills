---
name: performance
description: "Keep the work in step with what the caller needs. Apply when writing or reviewing queries, requests, loops, lists, caches or rendering."
---

# Performance

Goal: the work grows with what the caller needs, not with the size of the data. Never make code harder to read for speed unless you have a number that shows the gain. Don't micro-optimize without evidence.

Flag these:

- a query or request inside a loop (N+1). Batch it.
- a lookup inside a loop, like `find` or `includes` over a list. That is n². Build a map or set once.
- lists and queries with no limit or pagination;
- new queries that filter or sort on a column with no index;
- whole records fetched just to read one field;
- work redone on every render or request that could run once or be cached;
- animation frames scheduled because actors exist rather than because something is moving; verify that held and settled idle states stop the frame loop and real activity wakes it;
- allocation-free frame claims that omit fresh Map entry pairs or UI callbacks; cache hot-loop entries and trace invoked callbacks through projection and state updates;
- caches and in-memory collections that only grow;
- slow I/O that blocks a hot path or the UI thread;
- independent async calls awaited one after another;
- UI redrawn because an input changed identity but not value;
- a heavy dependency pulled in for a small job.
