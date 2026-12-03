---
name: correctness
description: "Make the code do what its callers expect on every input. Apply when writing or reviewing any change in behavior or signature."
---

# Correctness

Goal: the code does what its callers expect for every input, not just the one it was written for. Never let wrong behavior pass. It is a blocker, and you name it by the input that triggers it.

Walk each changed path with these inputs: empty, one, many, the boundary, missing, invalid, and the failure case. Then follow every changed function out to its callers.

Flag anything that breaks:

- a value that can be null where it is used;
- an async call that is not awaited;
- an off-by-one error, an inverted condition, or a comparison between the wrong types;
- two requests or jobs racing on the same data. Look for check-then-write, or read-modify-write, with no lock or transaction;
- a write that happens twice on a retry or a double click;
- a partial failure, where step two fails but step one's change stays;
- money in floats, or dates without a time zone.
