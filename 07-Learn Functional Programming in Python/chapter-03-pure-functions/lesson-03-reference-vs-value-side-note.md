# Reference vs. Value — Side Note

Companion to [Chapter 3, Lesson 3 — Reference vs. Value](lesson-03-reference-vs-value.md).

## Chat on confusion

I asked Boots to explain the lesson before connecting it to the assignment. The analogy alone was difficult to follow, so I asked for code examples. Comparing the integer and list calls helped me see which operations change the caller's data.

```python
def add_one(num: int) -> None:
    num = num + 1


def add_item(items: list[str]) -> None:
    items.append("banana")


my_number = 5
my_list = ["apple"]
add_one(my_number)
add_item(my_list)
print(my_number)
print(my_list)
```

```text
5
['apple', 'banana']
```

Both functions return `None`. The key difference is what happens inside them. `num = num + 1` rebinds a local name, while `items.append("banana")` changes the existing list. Boots' photocopy analogy helped introduce the difference in outcomes. Python's actual rule is that both parameters initially refer to the objects supplied by the caller.

## Assignment notes

The Doc2Doc exercise supplies a dictionary of format preferences. The goal is for `add_format()` and `remove_format()` to return updated settings while preserving the caller's defaults.

In my submitted code excerpt, both functions call `default_formats.copy()` before changing an entry. Adding sets the named format to `True`. Removing sets it to `False`, which keeps the key and marks it disabled. Boots reported that all assignment tests passed.

## Review of the two-part draft

The supplied review said the draft matched the lecture's simplified terminology. The main note keeps those terms for context and explains why the integer example involves rebinding without an automatic copy. It also clarifies the limits of `dict.copy()` for nested values.
