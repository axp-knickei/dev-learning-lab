# Reference vs. Value

## 1. Lecture information

- **Course** — Learn Functional Programming in Python
- **Chapter** — 3, Pure Functions
- **Lesson** — 3, Reference vs. Value
- **Programming language** — Python
- **Original lecture** — [Reference vs. Value on Boot.dev](https://www.boot.dev/lessons/42e8c3ce-7d93-4b9e-a216-d3116438d15d)
- **Companion note** — [Tutoring walkthrough and assignment notes](lesson-03-reference-vs-value-side-note.md)

## 2. Lecture overview

This lesson explains why appending to a list inside a function can change what the caller sees, while incrementing an integer parameter leaves the caller's variable unchanged. Both cases follow the same rule for passing arguments. The difference is whether the function changes an existing object or binds its local parameter to a different object. The lesson applies that distinction to a settings dictionary, where a shallow copy lets a function update top-level entries while preserving the defaults.

## 3. Learning objectives

- Predict whether an operation mutates an object or rebinds a local name.
- Explain why assigning a dictionary to a second name creates an alias.
- Use `dict.copy()` to update top-level settings without changing the input.
- Identify when nested objects remain shared after a shallow copy.

## 4. Key concepts explained

- **Argument passing.** Python binds a function's parameter to the object supplied by the caller. The lecture uses “by reference” and “by value” as introductory labels for the different results you can observe. Python uses the same binding rule for every type and does not automatically copy immutable arguments.
- **Mutation.** A mutable object, such as a list, dictionary, or set, can change in place. Any name referring to that object can observe the change. For example, `tags.append("functions")` changes the list itself.
- **Rebinding.** An assignment to a parameter changes what that local name refers to. With an integer, `count += 1` binds the local name to the incremented value. The caller's name keeps its original binding.
- **Shallow copying.** `other = original` creates a second name for the same dictionary. `other = original.copy()` creates a new dictionary whose entries refer to the same keys and values as before. Replacing a top-level entry affects only the new dictionary. Mutating a nested list can still affect both dictionaries.

## 5. Code examples and explanations

### Example 1 — Mutating a shared list

```python
def append_tag(tags: list[str], tag: str) -> None:
    tags.append(tag)


article_tags = ["python", "basics"]
append_tag(article_tags, "functions")
print(article_tags)
```

During the call, `tags` and `article_tags` refer to the same list. The function appends one item in place, so the caller sees the added tag even though the function returns `None`.

```text
['python', 'basics', 'functions']
```

### Example 2 — Rebinding an integer parameter

```python
def increment(count: int) -> int:
    count += 1
    return count


total = 10
updated_total = increment(total)
print(total, updated_total)
```

The parameter `count` first refers to the value `10`. The increment binds `count` to `11` inside the function. The caller captures the result in `updated_total`, while `total` still refers to `10`.

```text
10 11
```

### Example 3 — Updating a copy of a settings dictionary

```python
def enable_feature(config: dict[str, bool], feature: str) -> dict[str, bool]:
    updated = config.copy()
    updated[feature] = True
    return updated


defaults = {"logging": True, "cache": False}
print(enable_feature(defaults, "cache"))
print(defaults)
```

`copy()` creates a separate dictionary. The assignment replaces its top-level `"cache"` entry, so the caller's default remains `False`. The values are booleans, so this operation needs only a shallow copy.

```text
{'logging': True, 'cache': True}
{'logging': True, 'cache': False}
```

## 6. Common mistakes and misconceptions

1. **Using assignment as a copy.** After `updated = defaults`, writing `updated["cache"] = True` also changes what you see through `defaults`. Use `defaults.copy()` for independent top-level updates.
2. **Expecting a local assignment to update the caller.** Rebinding a parameter leaves the caller's name alone, even when the original object is mutable. Return the replacement and capture it in the caller when you need it.
3. **Assuming a shallow copy separates nested objects.** If a dictionary value is a list, appending through that value can still affect both dictionaries. Copy the nested list before appending when you need it to be independent.

## 7. Practical applications

These supplementary examples apply the lesson to scientific computing and bioinformatics.

- **Experiment settings.** Copy a dictionary of numeric thresholds before changing the cutoff for a single analysis.
- **Sequence filtering.** Build a new list of reads that pass a filter so the caller can still inspect the original reads.
- **Base counts.** Copy a template whose values are integer counts before accumulating counts for a sample.

## 8. Key takeaways

- A parameter starts out referring to the caller-supplied object.
- Rebinding a parameter changes its local binding.
- In-place changes are visible through every alias to the object.
- A shallow dictionary copy separates top-level entries and shares nested values.
- Preserving inputs avoids one kind of side effect. Purity also requires repeatable results and freedom from other observable effects.

## 9. Self-assessment questions

1. What happens to the caller's list if the function executes `items = items + ["new"]`? What if it executes `items.append("new")`?
2. Why does `new_settings = defaults` leave `defaults` vulnerable to changes?
3. A copied dictionary contains a list under `"formats"`. What happens if you append through the copy?

### Self-Assessment Answer Key

1. Concatenation creates a new list and the assignment rebinds the local name. Appending changes the shared list the caller supplied.
2. Both names refer to the same dictionary, so changing an entry through either name affects the same object.
3. Both dictionaries still refer to the same nested list, so both show the appended element.

## 10. Further learning and personal reflections

### Further learning

- **Shallow and deep copies.** Compare `dict.copy()` with `copy.deepcopy()` for nested data.
- **List copying.** Try `list.copy()` and slicing with `[:]`.
- **Tuple contents.** A tuple's element references are fixed, but a list stored in a tuple can still be mutated.

### Personal learning reflections

- **What I understood** —
- **What I found difficult** —
- **Mistakes I made** —
- **How I solved them** —
- **What I need to review** —
- **Date completed** —
