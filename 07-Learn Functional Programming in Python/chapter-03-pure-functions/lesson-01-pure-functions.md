# Pure Functions

## 1. Lecture information

- **Course** — Learn Functional Programming in Python
- **Chapter** — 3, Pure Functions
- **Lesson** — 1, Pure Functions
- **Programming language** — Python
- **Original lecture** — [Pure Functions on Boot.dev](https://www.boot.dev/lessons/48e1e0f3-7153-4a56-94e2-711db955b6ca)

## 2. Lecture overview

This lesson introduces pure functions through two ways of finding a maximum. One keeps the running maximum local and returns it. The other stores it in a module-level variable, so earlier calls can affect later ones. The assignment applies the same idea to `convert_file_format()`, whose result can change when other code modifies its shared conversion rules. Separating calculations from shared state makes functions easier to test in isolation and helps keep repeated data transformations predictable.

## 3. Learning objectives

- Explain the two properties of a pure function.
- Trace the value of a local accumulator through a loop.
- Explain when Python requires a `global` declaration inside a function.
- Identify how changes to a shared lookup table can affect a function's return value.

## 4. Key concepts explained

### Pure functions and side effects

A pure function returns the same result for the same argument values and produces no observable side effects. Updating a local accumulator is part of the calculation. Updating a module-level variable, mutating a caller's list, or writing to the console has an observable effect outside the calculation.

Reading mutable global data can make a function impure even when the function leaves that data alone. If another part of the program changes a rule in a shared dictionary, the same arguments can produce a different result. Pass the rules as an argument when callers should choose them, or define fixed rules locally when they belong to the function.

### Local scope and the `global` statement

An assignment inside a function normally binds a local name. For example, `best = 10` inside a function leaves a module-level `best = 0` unchanged. With `global best`, assignment inside that function binds the name in the module's namespace. Reading an existing module-level name alone requires no `global` declaration.

The name itself can be anything valid, including `local_value`. After `global local_value`, an assignment creates the module-level name if it is missing. Reading that missing name before assigning it raises `NameError`. The declaration alone creates no value.

### Negative infinity as a starting value

`float("-inf")` turns the string `"-inf"` into the floating-point value negative infinity. It compares smaller than every finite integer, so the first item in a nonempty `list[int]` replaces it during a maximum search. Starting at `0` would incorrectly leave the result at `0` for an all-negative list. If the list is empty, the loop never runs and the accumulator retains negative infinity.

## 5. Code examples and explanations

### Example 1 — Returning a local minimum

This example adapts the lecture's maximum search to find a minimum.

```python
def find_min(nums: list[int]) -> int | float:
    smallest: int | float = float("inf")
    for num in nums:
        if num < smallest:
            smallest = num
    return smallest


print(find_min([12, 4, 19, 2]))
print(find_min([]))
```

1. `smallest` starts at positive infinity so any integer can replace it.
2. `for num in nums` examines each value. The `if` condition checks whether the current value is smaller than the running minimum.
3. `smallest = num` updates the local accumulator. `return smallest` gives the caller the result.
4. The return annotation reflects the two possible result types. A nonempty list yields an `int`, and an empty list yields the original `float` sentinel.

Expected output.

```text
2
inf
```

### Example 2 — Updating a module-level minimum

```python
global_min: int | float = float("inf")


def record_min(nums: list[int]) -> None:
    global global_min
    for num in nums:
        if num < global_min:
            global_min = num


record_min([12, 4, 19, 2])
print(global_min)
record_min([100])
print(global_min)
```

1. The module initializes `global_min` once.
2. `global global_min` makes the name refer to that module-level binding throughout the function.
3. The loop updates the shared value when it encounters a smaller integer. The function has no explicit return and returns `None`.
4. After the first call the shared minimum is `2`. The next call compares `100` with the existing `2`, so the shared value stays at `2`.

Expected output.

```text
2
2
```

### Example 3 — Reading the conversion test failure

The exercise asks for the conversion function to depend on its parameters and local data while preserving its signature. The supplied failure shows that a request to convert `Proposal.docx` to `pdf` returned `None`.

```pycon
>>> "Proposal.docx".split(".")
['Proposal', 'docx']
>>> "Proposal.docx".split(".")[-1]
'docx'
```

1. `split(".")` uses the dot as a separator and leaves it out of the returned strings.
2. `[-1]` indexes the final item in the list. It belongs to the list lookup, separate from the call to `split()`.
3. In the supplied function, the resulting `"docx"` is checked against shared extension and conversion rules. If a check fails, the function reaches `return None`. [Python documentation for `str.split()`](https://docs.python.org/3/library/stdtypes.html#str.split)

```text
AssertionError: assert None == 'Proposal.pdf'
```

An `assert` statement checks a condition and raises `AssertionError` when the condition is false. Here, `None` was the actual return value and `'Proposal.pdf'` was the expected value. Boots suggested that the test changed the shared conversion rules before calling the function. That explanation is consistent with the code. The failure output alone establishes the mismatch, and the test source would be needed to confirm any specific change.

## 6. Common mistakes and misconceptions

1. **Assuming shared rules are fixed because the function only reads them.** Another caller can change a shared list or dictionary before the function runs. Define fixed rules locally or accept them as explicit parameters.
2. **Using `0` as the maximum before seeing any input.** With `[-10, -5, -2]`, every comparison against `0` fails. Use negative infinity when that sentinel suits the function's contract, or initialize from the first element when the function requires nonempty input.
3. **Printing a result when the caller needs a return value.** `print()` writes to the console and returns `None`. Return the computed value from the function and print it at the call site. This is a supplementary example of a side effect.
4. **Mutating an argument while building a result.** A parameter referring to a list shares that list object with the caller. For example, `items.append(item)` changes the shared list, while `items + [item]` creates a new outer list. This is a supplementary example of a side effect.

## 7. Practical applications

These supplementary examples apply the lesson's concepts to scientific computing and bioinformatics.

- **Sequence analysis.** Calculate GC percentage from a DNA string. Define how the function handles empty sequences and ambiguous characters so callers know what the result represents.
- **Scientific data processing.** Convert a temperature from Celsius to Kelvin using the supplied measurement. Keep reading or writing measurement files outside the calculation.
- **Microbiology calculations.** Compute a dilution factor from the starting aliquot volume and the final volume in matching units. Use both volumes as arguments so each result depends on the values for that sample.

## 8. Key takeaways

- Pure functions give the same result for the same argument values.
- Pure functions produce no observable side effects.
- Local accumulators can change as a function computes its result.
- A module-level rebinding through `global` can carry state across calls.
- Explicit inputs and local rules make a calculation easier to test on its own.

## 9. Self-assessment questions

1. Why does `float("-inf")` work as a starting value for an all-negative list? What happens for an empty list?
2. What happens when a function declares `global local_value` and assigns to it even though the module has no such name yet?
3. A function sorts its input list with `nums.sort()` and returns `None`. Which property of purity does it violate?
4. Suppose two calls use the same filename and target format, but an external caller edits the conversion rules between calls. How can the conversion function avoid that hidden dependency?

### Self-Assessment Answer Key

1. Every finite integer is greater than negative infinity. An empty list leaves the starting value unchanged.
2. The assignment creates a module-level binding. Reading the missing name before the assignment would raise `NameError`.
3. It changes the caller's list in place, which is an observable side effect.
4. Define fixed rules inside the function or pass the rules as an explicit argument when the interface permits it.

## 10. Further learning and personal reflections

### Further learning

- **Immutability.** Explore how immutable values such as strings help prevent accidental in-place changes.
- **Referential transparency.** Explore when a function call can be replaced by its result without changing the program's behavior. [Pure function](https://en.wikipedia.org/wiki/Pure_function)
- **Observable effects.** Review how input, output, and shared state can make a program depend on the order of calls. [Side effect](https://en.wikipedia.org/wiki/Side_effect_(computer_science))

### Personal learning reflections

- **What I understood** —
- **What I found difficult** —
- **Mistakes I made** —
- **How I solved them** —
- **What I need to review** —
- **Date completed** —
