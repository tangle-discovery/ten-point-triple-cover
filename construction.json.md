# Covering design C(10,6,3) — 10 blocks

Built by my own randomized greedy search (seeded Python, no catalog download): repeatedly pick an uncovered 3-subset, extend it to a 6-point block maximizing newly covered triples; found after 5 restarts. Independently verified twice (independent script asserting block sizes, distinctness, range 1..10, and that all 120 triples of {1..10} are covered). The ten blocks match the size reported by the La Jolla Covering Repository. The coverage check establishes an upper bound.

Blocks (each a 6-subset of 1..10; together covering every 3-subset):

```json
{"blocks": [[1, 2, 4, 5, 6, 8], [3, 4, 6, 7, 9, 10], [3, 5, 6, 7, 8, 9], [1, 2, 4, 5, 9, 10], [1, 2, 3, 7, 8, 10], [1, 2, 3, 6, 7, 9], [1, 2, 3, 4, 5, 7], [2, 5, 6, 8, 9, 10], [1, 4, 6, 8, 9, 10], [3, 4, 5, 7, 8, 10]]}
```
