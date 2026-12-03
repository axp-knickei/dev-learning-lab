# Map, Filter, and Reduce Review

## 1. Lecture information

- **Course:** Learn Functional Programming in Python
- **Chapter:** 2 — First-Class Functions
- **Lecture title:** Map, Filter, and Reduce Review
- **Programming language:** Python 3
- **Lecture URL:** [Map, Filter, and Reduce Review on Boot.dev](https://www.boot.dev/lessons/b4b98491-e995-40be-921d-6bd73d71c0f2)
- **Lesson number:** Not supplied.

## 2. Lecture overview

This lecture reviews the higher-order functions `map`, `filter`, and `reduce`. It contrasts imperative data processing, using loops and changing accumulator variables, with the functional approach of composing expressions.

Higher-order functions express what transformation to apply while delegating traversal. With pure callbacks, this can reduce explicit state management and support readable data pipelines in scientific computing and data analysis. These tools do not automatically make callbacks pure or eliminate internal iteration state.

## 3. Learning objectives

- Distinguish imperative iteration from declarative data processing.
- Identify changing loop state and the risks of mutating shared data.
- Implement aggregation with `functools.reduce` in place of an accumulator loop.
- Evaluate when composing pure functions improves maintainability.

## 4. Key concepts explained

### Imperative programming and functional composition

Imperative programming specifies commands step by step, often updating variables to reach a result. Functional composition connects operations so that one result becomes another operation's input.

For example, instead of appending transformed numbers inside a loop, pass a transformation to `map`. Functional composition with pure functions avoids changes to external state, but a callback that modifies shared data can still cause side effects.

Use these patterns when they make transformations, filtering, and aggregation easier to understand.

### Stateful iteration and reassignment

An accumulator loop carries a running result between iterations. Understanding it requires tracking that value over time.

For integers, `total = total + value` rebinds the name `total` to a new integer; it does not mutate the existing integer object. This differs from changing a mutable object, such as appending to a shared list.

Loops maintain iteration state, but they do not necessarily mutate shared data. Pure functions can contain loops and local reassignment.

### Aggregation with reduce

`functools.reduce` cumulatively applies a callable to an accumulator and the next iterable item, producing one final result.

The accumulator starts with an explicit initial value, if supplied, or otherwise the first item. This abstracts the running-state bookkeeping from the caller. Uses include products and custom folds; straightforward sums are usually clearer with `sum()`.

## 5. Code examples and explanations

### Example 1: Imperative accumulator loop

```python
def compute_product(numbers: list[int]) -> int:
    total: int = 1
    for num in numbers:
        total *= num
    return total


values: list[int] = [1, 2, 3, 4, 5]
print(compute_product(values))
```

- The function accepts integers and returns an integer.
- `total` starts at `1`, the multiplicative identity.
- The loop visits each number and reassigns `total` to the running product.
- The function returns the final result without changing the input list.

Expected output:

```text
120
```

The local accumulator changes across iterations. Debugging an incorrect result may require tracing its values. This function still has no external side effects.

### Example 2: Functional reduction

```python
import functools


def compute_product_functional(numbers: list[int]) -> int:
    return functools.reduce(lambda acc, item: acc * item, numbers)


values: list[int] = [1, 2, 3, 4, 5]
print(compute_product_functional(values))
```

- `import functools` makes the module available.
- The function returns the reduction result directly.
- The lambda multiplies the accumulated value by the current item.
- `numbers` supplies the iterable to reduce.

Expected output:

```text
120
```

Without an initial value, the calls follow `((((1 * 2) * 3) * 4) * 5)`. The caller has no explicit accumulator reassignment, although `reduce` still maintains an accumulator internally.

**Empty-input difference:** The loop returns `1` for an empty list. The reduction above raises `TypeError`. Supply `1` as the initial value to match the loop's behavior:

```python
return functools.reduce(lambda acc, item: acc * item, numbers, 1)
```

## 6. Common mistakes and misconceptions

These are general pitfalls, not claims about mistakes I personally made.

### Assuming higher-order functions automatically improve performance

Replacing a loop with `map`, `filter`, or `reduce` does not guarantee faster execution. Performance depends on the operation, callback overhead, and Python implementation. Choose the clearest approach and measure if performance matters.

### Forgetting to import reduce

Unlike the built-ins `map` and `filter`, Python 3's `reduce` belongs to `functools`.

```python
# Incorrect if reduce has not been imported:
# result = reduce(lambda x, y: x + y, [1, 2, 3])

import functools

result = functools.reduce(lambda x, y: x + y, [1, 2, 3])
```

Alternatively, `from functools import reduce` allows calling `reduce(...)` directly.

### Misunderstanding the reducer callback

Each reduction step supplies two positional arguments: the accumulator and the current item. It does not supply an index.

```python
# Incorrect: callback cannot accept both supplied arguments.
# functools.reduce(lambda x: x * 2, [1, 2, 3, 4])

# Correct:
functools.reduce(lambda acc, item: acc * item, [1, 2, 3, 4])
```

The callable must accept these two arguments; it can also have extra optional parameters. With one input iterable, `map` supplies one item per call; with multiple iterables, it supplies one item from each.

## 7. Practical applications

These are supplementary applications, beyond the basic mathematical examples supplied in the lecture notes.

### Combining per-base correctness probabilities — bioinformatics

Under an **independence assumption**, multiply per-base correctness probabilities to estimate the probability that all bases are correct. This is not a sum of Phred scores, and correlated errors can invalidate the assumption.

```python
import functools

error_probs: list[float] = [0.01, 0.02, 0.01, 0.05]

joint_accuracy: float = functools.reduce(
    lambda acc, prob: acc * (1.0 - prob), error_probs, 1.0
)
```

### Finding shared motifs — sequence data processing

Given sets of motifs already identified in each sample, intersect them to find motifs present in every set. This does not discover motifs from raw sequences.

```python
import functools

sample_motifs: list[set[str]] = [
    {"ATCG", "GCTA", "CGTA"},
    {"ATCG", "CGTA", "TTTA"},
    {"ATCG", "AAAA", "CGTA"},
]

shared_motifs: set[str] = functools.reduce(
    lambda common, current: common.intersection(current), sample_motifs
)
# Result: {'ATCG', 'CGTA'} (set display order can vary)
```

`intersection` returns a new set without changing the input sets. This example requires a nonempty list of sets.

## 8. Key takeaways

- Accumulator loops expose running-state bookkeeping; local reassignment differs from mutating shared objects.
- Pure functions can use loops, and higher-order functions can have impure callbacks.
- Composition expresses transformations by connecting operations.
- `reduce` passes an accumulator and current item to its callback; an initial value defines empty-input behavior.
- Choose clarity rather than assuming functional tools improve runtime speed.

## 9. Self-assessment questions

1. Why can changing accumulator values complicate debugging? Does using a loop necessarily make a function impure?
2. What call structure does `reduce(f, [a, b, c])` produce without an initial value?
3. Which of `map`, `filter`, or `reduce` aggregates a list of amino acid masses into a scalar total? What simpler built-in would normally suit summing those values?
4. Do Python's `map` and `filter` require importing `functools`?

### Self-Assessment Answer Key

1. Debugging may require tracking values across iterations. A loop using only local state can still be part of a pure function.
2. `f(f(a, b), c)`: the first result becomes the next accumulator.
3. `reduce` performs aggregation; `sum(masses)` is usually clearer for a simple total. A full molecular-weight calculation must also account for the mass definitions and peptide-bond formation.
4. No. Both are built-ins; `reduce` must be imported from `functools` or accessed through the imported module.

## 10. Further learning and personal reflections

### Further learning

- **Lazy evaluation:** How `map` and `filter` return iterators rather than lists.
- **Comprehensions:** Compare their readability with higher-order functions.
- **The operator module:** Use `operator.mul` or `operator.add` instead of simple lambdas.

### Personal learning reflections

- **What I understood:** I am sleepy right now.
- **What I found difficult:** Because the assignment is multiple choice, I don't have any problem.
- **Mistakes I made:** I made no mistakes.
- **How I solved them:**
- **What I need to review:**
- **Date completed:** 1 December (year not supplied).
