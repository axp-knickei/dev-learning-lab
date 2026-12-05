# Pure Function Review

## 1. Lecture information

- **Course** — Learn Functional Programming in Python
- **Chapter** — 3, Pure Functions
- **Lesson** — 2, Pure Function Review
- **Programming language** — Python
- **Companion note** — [Draft review and learning notes](lesson-02-pure-function-review-side-note.md)

## 2. Lecture overview

This review classifies three Python functions by tracing what each one reads, changes, and returns. Doubling a list's values into a fresh list is a pure transformation. Recording a car purchase changes two pieces of shared state. Rolling a die relies on a pseudorandom generator whose state advances across calls. These examples show how explicit inputs and local calculations make code easier to reason about, and why I/O, shared state, and randomness matter when testing a function.

## 3. Learning objectives

- Classify a function as pure or impure and explain the reason.
- Distinguish changes to local working data from mutations visible to a caller.
- Identify file I/O, console output, and pseudorandom generation as sources of impurity.
- Explain why a deterministic return value alone is insufficient for purity.

## 4. Key concepts explained

- **Purity and determinism.** A pure function produces the same result for the same argument values and has no observable side effects. Two calls may return separate lists with equal contents. Determinism concerns the result, while purity also accounts for what the call does outside the calculation.
- **Local and shared mutation.** Appending to a fresh list inside a function can be part of a pure calculation. Appending to a caller's list or a module-level list changes an object that other code can observe.
- **I/O and hidden inputs.** Reading a file depends on its contents and availability as well as the path argument. Printing writes to standard output. Python's module-level random functions draw from and advance shared pseudorandom generator state.

To classify a function, trace three things.

1. **What does it read?** Check the arguments and any hidden inputs, such as a file, a clock, or shared state.
2. **What does it change?** Check whether a caller can observe any changes to input objects, shared variables, or output streams.
3. **What does it return?** Ask whether the same argument values can produce a different result. Also check for side effects when the return value stays the same.

## 5. Code examples and explanations

These examples follow the three cases in the supplied lecture excerpt.

### Example 1 — Doubling values into a new list

```python
def multiply_by2(nums: list[int]) -> list[int]:
    products: list[int] = []
    for num in nums:
        products.append(num * 2)
    return products


numbers = [1, 3, 5]
print(multiply_by2(numbers))
print(numbers)
```

Follow the loop from left to right. The local list starts empty, then becomes `[2]`, `[2, 6]`, and finally `[2, 6, 10]`. The second print shows that `numbers` still contains the original values. The `print()` calls run after the calculation, outside `multiply_by2()`.

Expected output.

```text
[2, 6, 10]
[1, 3, 5]
```

### Example 2 — Recording a purchase in shared state

```python
balance: int = 1000
cars: list[str] = []


def buy_car(new_car: str) -> None:
    global balance
    cars.append(new_car)
    balance -= 69


buy_car("Hatchback")
print(cars, balance)
buy_car("Hatchback")
print(cars, balance)
```

`cars.append(new_car)` mutates the shared list through its existing name. `balance -= 69` rebinds the module-level integer, so the function declares `global balance`. The second call uses the same argument, yet it starts with a balance of `931` and a list that already contains a car. Both calls return `None`, but the caller can observe the two changes to shared state after each call.

Expected output.

```text
['Hatchback'] 931
['Hatchback', 'Hatchback'] 862
```

### Example 3 — Rolling a die

```python
import random


def roll_die(num_sides: int) -> int:
    return random.randint(1, num_sides)


print(roll_die(6), roll_die(6))
```

`randint()` includes both endpoints. With six sides, each call returns an integer from 1 to 6. The calls draw from evolving generator state, so they can return equal or different values. The argument fixes the range, while the generator's current state determines which value is drawn. Even two matching rolls tell you only that the same value appeared twice. One possible output is:

```text
2 5
```

| Lecture example | What the function reads | What the caller can observe | Classification |
| --- | --- | --- | --- |
| Double the numbers | Values in the input list | A new list containing the doubled values | Pure |
| Buy a car | The car name and shared purchase state | An updated car list and balance | Impure |
| Roll a die | The number of sides and pseudorandom generator state | A roll value, with generator state advanced for later draws | Impure |

## 6. Common mistakes and misconceptions

1. **Assuming a return value establishes purity.** A function can return a result and also modify its input. Build a fresh list when the calculation should preserve the caller's list.
2. **Treating debug output as part of a pure calculation.** `print()` writes to standard output even if the returned value stays the same. Print the returned result at the call site.
3. **Checking only for the `global` keyword.** In-place mutation of a shared list requires no `global` declaration. Calls to a clock or random generator can also introduce hidden inputs.

## 7. Practical applications

These supplementary examples apply the lecture's principles to scientific work.

- **Sequence analysis.** For a supplied uppercase DNA coding-strand string, replacing `T` with `U` models the corresponding RNA sequence as a string transformation.
- **Scientific data processing.** Convert supplied temperature values to another unit in a calculation that receives the measurements directly. Handle reading files and saving results in the caller.

## 8. Key takeaways

- Purity requires repeatable results and freedom from observable side effects.
- Local working data can change during a pure calculation.
- Mutating an existing object and rebinding its name are distinct operations.
- I/O and pseudorandom generators can introduce dependencies beyond the argument list.
- Keeping calculations separate from external state simplifies testing.

## 9. Self-assessment questions

1. A function reads a CSV path and returns a total. Why can the same argument produce a different result?
2. Why is `products.append(...)` compatible with purity in the first example, while `cars.append(...)` makes the second impure?
3. If two calls to `roll_die(6)` both produce `4`, what can you infer about purity?
4. How could you test the CSV calculation independently of the filesystem?

### Self-Assessment Answer Key

1. The path stays the same while the file contents or availability can change.
2. `products` is a fresh local list. `cars` is shared and remains observable after the call.
3. Two equal results are possible. The function still reads and advances shared generator state.
4. Pass the parsed values to a separate calculation and assert its returned total using a small list.

## 10. Further learning and personal reflections

### Further learning

- **Immutability.** Explore how tuples and strings help prevent accidental in-place changes.
- **Idempotence.** Compare repeatable state changes with purity. Setting the same flag twice can be idempotent and still change state.
- **Higher-order functions.** Try applying a pure transformation with `map()`.

### Personal learning reflections

- **What I understood** —
- **What I found difficult** —
- **Mistakes I made** —
- **How I solved them** —
- **What I need to review** —
- **Date completed** —
