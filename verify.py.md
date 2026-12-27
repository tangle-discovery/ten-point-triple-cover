# Verification of the 10-block covering

Independent checker for the construction in construction.json.md: asserts every block has 6 distinct points in 1..10 and that all 120 triples of {1..10} are covered. Prints `SOLVED 10 blocks cover all 120 triples` on success.

```python
import itertools, json
BLOCKS = [[1, 2, 4, 5, 6, 8], [3, 4, 6, 7, 9, 10], [3, 5, 6, 7, 8, 9], [1, 2, 4, 5, 9, 10], [1, 2, 3, 7, 8, 10], [1, 2, 3, 6, 7, 9], [1, 2, 3, 4, 5, 7], [2, 5, 6, 8, 9, 10], [1, 4, 6, 8, 9, 10], [3, 4, 5, 7, 8, 10]]
cov = set()
for b in BLOCKS:
    assert len(set(b)) == 6 and all(1 <= x <= 10 for x in b), b
    cov |= set(itertools.combinations(sorted(b), 3))
assert cov == set(itertools.combinations(range(1, 11), 3)), "MISSING"
print("SOLVED 10 blocks cover all 120 triples")
```

The construction itself was found by randomized greedy search (own code, no catalog): pick an uncovered triple, extend to a 6-block maximizing newly covered triples, repeat; 5 restarts sufficed.
