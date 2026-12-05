# Pure Function Review — Side Note

Companion to [Pure Function Review](lesson-02-pure-function-review.md). This note preserves the review feedback from the supplied draft and the distinctions it helped clarify.

## Draft review

- **Connect the examples to the lecture.** The draft used measurement doubling, gene registration, and a coin toss as analogues. The main note follows the supplied lecture's doubling loop, car purchase, and die roll.
- **Give comparison functions different names.** Two definitions of `normalize_counts` in the same scope bind the same name in succession. Distinct names let you call each implementation and compare their effects.
- **Label random output as one possible result.** A demonstration can show two different rolls. Equal rolls are also valid, so a test should check the bounds without requiring the rolls to differ.

## Comparing in-place changes with a fresh result

The first function updates the caller's list. The second builds a fresh list. Both compute the same values from equivalent inputs, but the first also changes data the caller can observe.

```python
def clamp_counts_in_place(counts: list[int]) -> list[int]:
    for index, count in enumerate(counts):
        counts[index] = max(0, count)
    return counts


def clamped_counts(counts: list[int]) -> list[int]:
    return [max(0, count) for count in counts]


original = [-2, 4]
print(clamped_counts(original), original)
print(clamp_counts_in_place(original), original)
```

Expected output.

```text
[0, 4] [-2, 4]
[0, 4] [0, 4]
```

In the first output line, `clamped_counts()` returns `[0, 4]` and the caller can still inspect its original `[-2, 4]`. In the second line, `clamp_counts_in_place()` assigns `0` to the first element of that same original list. The two results look alike, so printing the original list is what reveals the side effect.

## A calculation you can test without a file

Suppose a CSV stores counts of 4, 0, and 7. Read and parse the file first, then pass the numbers to a separate function.

```python
def total_counts(counts: list[int]) -> int:
    return sum(counts)


assert total_counts([4, 0, 7]) == 11
assert total_counts([]) == 0
```

These assertions exercise the calculation using values supplied directly by the test. The code that opens the file can be checked separately with a small CSV fixture. This way, a failing calculation test points to the calculation or its expected result.

## Source coverage

The supplied excerpt contains the three classification examples. The draft review also refers to interactive quiz data. The notes are based on the supplied excerpt and draft.
