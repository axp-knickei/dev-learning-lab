# Pure Functions — Side Note

Companion to [Chapter 3, Lesson 1 — Pure Functions](lesson-01-pure-functions.md). These notes collect the questions, references, and initial test failure that supported my study of the lesson.

## Chat on confusion

### What does `float("-inf")` mean?

The string `"-inf"` tells `float()` to create negative infinity. In the lecture's maximum search, any integer can replace this initial value. For `[-10, -5, -2]`, the running maximum moves from negative infinity to `-10`, then `-5`, then `-2`. Starting at `0` would give the wrong result because the loop would never update it.

### Does `global local_value` work even with that name?

Yes. Assignment in a function normally binds a local name. The declaration `global local_value` tells Python to use the module's namespace for that name. An assignment then creates or updates the module-level binding. If no such name exists when the function tries to read it, Python raises `NameError`.

### Why is the dot missing after `filename.split(".")[-1]`?

Splitting `"Proposal.docx"` on `"."` produces `["Proposal", "docx"]`. The dot marks where to split and is left out of the pieces. The index `[-1]` selects the last piece, `"docx"`.

### Why did the test get `None`?

I asked what `assert` meant and why the actual result was `None`. An `assert` checks a condition and raises `AssertionError` when the condition is false. Here, the test compared the returned `None` with the expected string `"Proposal.pdf"`.

Your follow-up distinguished reading the collections from changing them. The conversion function only reads them, and other code can still modify their contents before the call. Boots suggested that the test removed `"pdf"` from the allowed conversions for `"docx"`. The test output confirms the return-value mismatch. Confirming the proposed mutation would require seeing the test code.

## Side notes from references

These summaries draw on the excerpts collected on December 5, 2026.

### Pure functions and referential transparency

The supplied reference describes purity in terms of stable results and the absence of observable side effects. **Referential transparency** means an expression can be replaced by its value without changing the program's observable behavior. The reference's C++ example illustrates that internal state can be unobservable when a function never exposes it and the state has no observable effect. [Pure function](https://en.wikipedia.org/wiki/Pure_function)

### Side effects and evaluation order

Rebinding shared state, mutating a caller's data, and performing I/O can affect what later operations observe. When such effects are present, the result of running a program can depend on the order of operations and on what happened earlier. [Side effect](https://en.wikipedia.org/wiki/Side_effect_(computer_science))

### `str.split(sep=None, maxsplit=-1)`

- An explicit separator is removed from the resulting pieces. Adjacent or trailing separators can produce empty strings.
- `maxsplit` limits the number of splits. Its default, `-1`, permits all available splits.
- With no separator or with `None`, runs of whitespace act as one separator, and leading or trailing whitespace produces no empty pieces.
- The default `maxsplit=-1` belongs to the split operation. The separate index `[-1]` selects the last item of a sequence. [Python documentation for `str.split()`](https://docs.python.org/3/library/stdtypes.html#str.split)

```pycon
>>> "a,,b,".split(",")
['a', '', 'b', '']
>>> "a,b,c".split(",", maxsplit=1)
['a', 'b,c']
>>> "  a   b  ".split()
['a', 'b']
```

## Assignment — Initial state

The exercise asks for `convert_file_format(filename: str, target_format: str) -> str | None` to depend only on its inputs and local data. The function signature is part of the exercise requirements.

The supplied starter function reads two module-level collections, `valid_extensions` and `valid_conversions`. It first checks whether the current extension was supported, then whether the requested target was allowed for that extension. If either check fails, it returns `None`.

The relevant part of the starter function reads both shared collections in its condition.

```python
current_format = filename.split(".")[-1]
if (
    current_format in valid_extensions
    and target_format in valid_conversions[current_format]
):
    return filename.replace(current_format, target_format)
return None
```

The initial test run reported the following mismatch.

```text
Inputs:
 * filename: Proposal.docx
 * target_format: pdf
Expected: Proposal.pdf
Actual:   None

/home/pyodide/main_test.py:47: AssertionError: assert None == 'Proposal.pdf'
1 failed, 4 deselected
```

## Review of the two-part draft

- The draft review identified console output and in-place mutation of arguments as supplementary examples. The [main note's common mistakes section](lesson-01-pure-functions.md#6-common-mistakes-and-misconceptions) labels them accordingly.
- The review noted that the minimum example yields an integer for nonempty input and a floating-point infinity sentinel for empty input. The main note's maximum example makes the same distinction with `int | float`.
