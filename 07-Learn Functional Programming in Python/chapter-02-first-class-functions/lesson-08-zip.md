# Python zip: Pairing Iterables Element by Element

## 1. Lecture information

- **Course:** Learn Functional Programming in Python
- **Chapter:** 2 — First-Class Functions
- **Lesson:** 8 — Zip
- **Programming language:** Python 3
- **Date and time:** 3 December 2026, 7:58 PM (Asia/Jakarta, UTC+07:00)
- **Original lecture URL:** [Zip on Boot.dev](https://www.boot.dev/lessons/8a7821d7-121a-4293-94df-71890ea3ce5b)

## 2. Lecture overview

Python's built-in `zip` function combines iterables into an iterator of tuples. Each tuple holds one item from each input at the same position.

This connects to functional programming, where data is transformed by composing small tools such as `zip`, `filter`, and `map`. It also helps combine parallel sequences, such as names and measurements, into records.

## 3. Learning objectives

By the end of this lecture, I should be able to:

- Describe what `zip` returns and how it pairs elements by position.
- Convert a zip result into a list using `list()`.
- Predict the output for lists of equal and unequal lengths.
- Annotate integer pairs with `list[tuple[int, int]]`.
- Combine `zip` with `filter` to keep pairs that meet a condition.

## 4. Key concepts explained

### zip

`zip` accepts iterables and returns an iterator of tuples. The i-th tuple contains the i-th element of each input.

Think of a jacket zipper: two rows of teeth join tooth by tooth. Similarly, aligned lists can become records containing related values.

```python
ids: list[str] = ["s1", "s2"]
values: list[float] = [0.5, 0.9]
print(list(zip(ids, values)))
# [('s1', 0.5), ('s2', 0.9)]
```

### Tuples as the output items

A tuple is an ordered, immutable collection of values. Each pair is a small bundle: index `0` selects its first value and index `1` selects its second.

```python
pair = ("s1", 0.5)
print(pair[0])  # s1
```

Tuples keep small, fixed groupings together without requiring a custom class.

### Converting the result with list()

`zip` returns a lazy iterator, producing tuples when requested. `list()` consumes it and stores the remaining tuples in a list.

Use a list when you need to display all pairs, index them, or reuse them. An exhausted iterator has no items left; creating a list does not reset it.

### Filtering pairs with filter

`filter(function, iterable)` returns an iterator containing items for which the function returns a truthy value. The function acts as a gatekeeper, keeping or dropping each pair.

Combine it with `zip` to select records by a rule. Use `list()` when you need to store the filtered results.

### Supplementary: unequal lengths

By default, `zip` stops at the shortest input. Extra items do not appear in the output. This is supplementary Python behavior rather than a claim about what the lecture explicitly covers.

## 5. Code examples and explanations

### Example 1: Basic zip

```python
genes: list[str] = ["BRCA1", "TP53", "EGFR"]
counts: list[int] = [12, 30, 7]

pairs: list[tuple[str, int]] = list(zip(genes, counts))
print(pairs)
```

The first two lines define lists of equal length. `zip(genes, counts)` creates an iterator of pairs, and `list(...)` collects them. `print` displays the list.

Expected output:

```text
[('BRCA1', 12), ('TP53', 30), ('EGFR', 7)]
```

Python pairs items at position 0, then 1, then 2. The argument order determines the tuple order: genes come first, counts second.

### Example 2: Unequal lengths

```python
a: list[int] = [1, 2, 3, 4]
b: list[str] = ["x", "y"]

print(list(zip(a, b)))
```

`a` has four items and `b` has two. Pairing stops when `b` is exhausted.

Expected output:

```text
[(1, 'x'), (2, 'y')]
```

The values `3` and `4` do not appear in the result. By default, no error reports the mismatch.

### Example 3: Zip combined with filter

```python
temps: list[float] = [36.6, 39.2, 37.0]
labels: list[str] = ["A", "B", "C"]

pairs: list[tuple[str, float]] = list(zip(labels, temps))
fevers = list(filter(lambda p: p[1] > 38.0, pairs))
print(fevers)
```

`zip` creates `(label, temperature)` pairs. The lambda checks whether the second element, `p[1]`, exceeds `38.0`. `filter` keeps qualifying pairs, and `list()` collects them.

Expected output:

```text
[('B', 39.2)]
```

Only `("B", 39.2)` passes this example's numeric condition. `filter` takes the function first and the iterable second.

These expected outputs are derived by reasoning about the code, rather than execution.

## 6. Common mistakes and misconceptions

These are general pitfalls, not a record of mistakes I personally made.

### Printing a zip object directly

It is easy to assume `zip` returns a list. Printing the iterator displays its representation rather than all its pairs.

```python
a: list[int] = [1, 2]
b: list[int] = [3, 4]

print(zip(a, b))        # <zip object at 0x...>
print(list(zip(a, b)))  # [(1, 3), (2, 4)]
```

Use `list()` to display all pairs, or iterate over them individually.

### Reusing an exhausted iterator

An iterator can look like a reusable collection, but consuming it advances it.

```python
z = zip([1, 2], [3, 4])
print(list(z))  # [(1, 3), (2, 4)]
print(list(z))  # []

pairs: list[tuple[int, int]] = list(zip([1, 2], [3, 4]))
print(pairs)  # Reusable list
print(pairs)
```

Store the result as a list when you need to use it repeatedly.

### Assuming unequal lengths raise an error

Default `zip` behavior silently stops at the shortest input. Compare list lengths before zipping when alignment matters. This length-handling advice is supplementary.

### Mixing up filter's argument order

Remember: function first, iterable second.

```python
pairs = [("a", 1), ("b", 5)]

# Incorrect:
# list(filter(pairs, lambda p: p[1] > 2))  # TypeError

# Correct:
result = list(filter(lambda p: p[1] > 2, pairs))
```

Read it as "filter by this rule, over this data."

### Filtering the wrong tuple position

Indexes start at `0`. Check the order passed to `zip`: its first argument supplies `p[0]`, and its second supplies `p[1]`.

## 7. Practical applications

The applications below are supplementary examples, not claims about the lecture's examples.

### Pairing sequence IDs with lengths — bioinformatics

```python
ids: list[str] = ["seq1", "seq2", "seq3"]
lengths: list[int] = [150, 90, 300]

records: list[tuple[str, int]] = list(zip(ids, lengths))
long_seqs = list(filter(lambda r: r[1] >= 100, records))
# [('seq1', 150), ('seq3', 300)]
```

### Matching colony labels to counts — microbiology

```python
plates: list[str] = ["P1", "P2", "P3"]
colonies: list[int] = [12, 0, 45]

growth = list(filter(lambda r: r[1] > 0, zip(plates, colonies)))
# [('P1', 12), ('P3', 45)]
```

### Joining measurements with quality flags — scientific data processing

Pair readings with status labels from an aligned list, then keep pairs whose status is `"ok"`. Ensure both lists describe the same records in the same order.

## 8. Key takeaways

- `zip` groups items from iterables by position.
- Each output item is a tuple ordered like the input arguments.
- `zip` returns a lazy iterator; `list()` materializes its remaining items.
- By default, unequal inputs stop at the shortest iterable.
- `filter(function, iterable)` keeps items with truthy predicate results and can consume zipped pairs.

## 9. Self-assessment questions

1. What does `list(zip([1, 2, 3], ["a", "b"]))` produce, and why?
2. Why does calling `list()` on the same zip iterator twice give a different second result?
3. Given `pairs = [("x", 3), ("y", 8)]`, what does `p[1]` refer to inside a filter lambda? What would `p[0]` select?
4. You zip 100 sample IDs with 98 results. What happens by default, and how could you detect the problem?
5. Why can `zip` and `filter` be useful in a functional pipeline?

### Self-Assessment Answer Key

1. `[(1, 'a'), (2, 'b')]`. The shorter input is exhausted after two pairs.
2. The first call exhausts the iterator; the second finds nothing left and returns `[]`.
3. `p[1]` is the number; `p[0]` is the string label.
4. Only 98 pairs are produced, with no error. Compare list lengths before zipping.
5. `zip` groups related values and `filter` selects them using a function. Their lazy iterators can be composed without manually managing an accumulator list. `zip` itself does not take a callback.

## 10. Further learning and personal reflections

### Further learning

- `map`: transforming every item with a function.
- Tuple unpacking in loops: `for name, value in pairs`.
- `itertools.zip_longest`: retaining positions when inputs have unequal lengths.

### Personal learning reflections

- **What I understood:**
- **What I found difficult:**
- **Mistakes I made:**
- **How I solved them:**
- **What I need to review:**
- **Date completed:**
