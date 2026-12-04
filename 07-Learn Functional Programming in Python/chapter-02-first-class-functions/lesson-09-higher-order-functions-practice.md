# Higher-Order Functions Practice

## 1. Lecture information

- **Course** — Learn Functional Programming in Python
- **Chapter** — 2, First-Class Functions
- **Lesson** — 9, Higher-Order Functions Practice
- **Programming language** — Python
- **Date completed** — 4 December 2026, 07:34 a.m.
- **Original lecture** — [Higher-Order Functions Practice on Boot.dev](https://www.boot.dev/lessons/6aa48761-f6bc-4459-8f00-3e9ff6ec2cbb)

## 2. Lecture overview

This lesson reinforces functional programming in Python by combining higher-order functions (`map` and `filter`), anonymous functions (`lambda`), tuple concatenation, and set conversion into a single data-processing pipeline. Each step expresses a transformation or filtering rule. In data analysis and scientific computing, small, focused operations can make pipelines easier to reason about, compose, and test.

## 3. Learning objectives

- Combine two tuples into a single sequence using tuple concatenation (`+`).
- Transform every element of an iterable using `map()` with a lambda function.
- Remove unwanted elements using `filter()` with a predicate lambda.
- Deduplicate processed items by converting an iterable into a set.
- Compose `map()`, `filter()`, and `set()` into a readable, multiline expression.

## 4. Key concepts explained

### Higher-order functions

A higher-order function takes a function as an argument, returns a function, or both. `map(func, iterable)` applies `func` to each item. `filter(func, iterable)` keeps items for which `func` returns a truthy value. These functions handle iteration while you define what to do with each item.

```python
numbers: tuple[int, ...] = (1, 2, 3, 4)
doubled = list(map(lambda n: n * 2, numbers))
evens = list(filter(lambda n: n % 2 == 0, numbers))
```

### Lambda functions

A lambda is an anonymous, single-expression function written inline as `lambda parameters: expression`. Lambdas keep short transformation and filtering rules close to where they are used. Use a named `def` function when the logic requires multiple statements or is hard to read inline.

```python
is_positive = lambda x: x > 0
```

### String methods

- `.upper()` returns an uppercase string. Standardizing case lets values like `"gene"` and `"GENE"` deduplicate to a single entry.
- `.isdigit()` checks whether a nonempty string consists entirely of digit characters. This can help detect numeric-only entries that represent invalid or corrupted text records.

```python
sample: str = "rna_seq"
normalized: str = sample.upper()  # "RNA_SEQ"
is_numeric: bool = "90210".isdigit()  # True
```

### Sets

A set is an unordered collection of unique, hashable elements. Sets support membership testing, deduplication, union, intersection, difference, and symmetric difference. Convert an iterable such as a `map` or `filter` object with `set(...)` when you need unique values and order does not matter.

```python
tags: tuple[str, ...] = ("A", "B", "A", "C")
unique_tags: set[str] = set(tags)  # {"A", "B", "C"}
```

## 5. Code examples and explanations

### Example 1 — Transforming and filtering a combined tuple

```python
def clean_labels(
    primary: tuple[str, ...], secondary: tuple[str, ...]
) -> set[str]:
    return set(
        filter(
            lambda label: not label.isdigit(),
            map(lambda label: label.upper(), primary + secondary),
        )
    )


result = clean_labels(("alpha", "beta"), ("BETA", "404", "gamma"))
print(result)
```

1. `primary + secondary` concatenates the two tuples.
2. `map(lambda label: label.upper(), ...)` converts each string to uppercase.
3. `filter(lambda label: not label.isdigit(), ...)` keeps strings that are not composed entirely of digits.
4. `set(...)` consumes the filter iterator and collects the remaining unique strings.

Expected output, with order allowed to vary.

```text
{'ALPHA', 'BETA', 'GAMMA'}
```

`map()` and `filter()` return lazy iterators. Calling `set()` consumes the filtered results and evaluates the pipeline in a single pass over the combined tuple.

### Example 2 — Separating steps for readability

```python
def normalize_ids(raw_ids: tuple[str, ...]) -> set[str]:
    upper_ids = map(lambda item: item.upper(), raw_ids)
    valid_ids = filter(lambda item: not item.isdigit(), upper_ids)
    return set(valid_ids)


print(normalize_ids(("id_1", "999", "ID_1", "id_2")))
```

1. `upper_ids = map(...)` creates an iterator that yields uppercase strings.
2. `valid_ids = filter(...)` chains a filter onto `upper_ids` to exclude digit-only strings.
3. `return set(valid_ids)` consumes both iterators and returns the deduplicated set.

Expected output, with order allowed to vary.

```text
{'ID_1', 'ID_2'}
```

Descriptive intermediate variables preserve lazy execution and make each step easier to read and debug.

## 6. Common mistakes and misconceptions

1. **Returning a lazy iterator when a set is required.** In Python 3, `map()` and `filter()` return iterators. Consume the final iterator with `set()` for unique values or with `list()` or `tuple()` when order and duplicates matter.

   ```python
   # Returns a filter iterator
   def get_valid(items: tuple[str, ...]):
       return filter(lambda s: not s.isdigit(), items)

   # Returns a set
   def get_valid(items: tuple[str, ...]) -> set[str]:
       return set(filter(lambda s: not s.isdigit(), items))
   ```

2. **Inverting the filter condition.** Read `filter(predicate, iterable)` as “keep items where the predicate is truthy.”

   ```python
   only_digits = filter(lambda s: s.isdigit(), ("A", "123", "B"))
   valid_text = filter(lambda s: not s.isdigit(), ("A", "123", "B"))
   ```

3. **Deduplicating before normalizing case.** Sets compare strings case-sensitively, so `"gene"` and `"GENE"` are distinct. Apply `.upper()` before constructing the final set.

## 7. Practical applications

These supplementary examples apply the lesson's concepts to scientific data.

- **Bioinformatics.** Combine gene lists from two sequencing runs, normalize case where the naming convention permits it, remove numeric placeholder IDs, and deduplicate the symbols.
- **Microbiology.** Merge primary and backup plate labels from a lab log and remove digit-only entries when the labeling scheme treats them as invalid.
- **Scientific data processing.** Standardize case across metadata tags and remove invalid numeric entries before downstream analysis.

## 8. Key takeaways

- `map()` transforms items and `filter()` selects items without explicit loops.
- Lambda expressions provide concise, inline, single-expression functions.
- `filter(predicate, iterable)` retains elements for which the predicate returns a truthy value.
- `map()` and `filter()` return lazy iterators. A call such as `set()` consumes the iterator and produces a collection.
- Normalize text before building a set to deduplicate values that differ only in the supported case normalization.

## 9. Self-assessment questions

1. Why does `set(map(lambda s: s.upper(), ("a", "A")))` contain one element instead of two?
2. What happens if you pass a filter object directly to `len()`?
3. Why does `filter(lambda s: not s.isdigit(), ("123", "A1", "45"))` keep `"A1"`?
4. In a pipeline combining `map()` and `filter()`, when does changing their order affect the final set?

### Answer key

1. `map()` converts both strings to `"A"`. The set stores a single copy.
2. Python raises `TypeError` because a filter iterator does not support `len()`.
3. `"A1".isdigit()` is `False` because `"A"` is a letter. The negated predicate is therefore `True`.
4. Order matters when the transformation changes whether an item passes the predicate. For example, uppercasing first changes the behavior of a predicate that keeps strings equal to `"A"`. Uppercasing does not change the result of `.isdigit()` in this pipeline.

## 10. Further learning and personal reflections

### Further learning

- List and set comprehensions as alternatives to `map()` and `filter()`.
- `functools.reduce` for aggregating an iterable into a single value.
- Pure functions and immutability in functional data pipelines.

### Personal learning reflections

- **What I understood.** The first instruction to combine tuples is easy to understand.
- **What I found difficult.** How to use `set` and combine it together with filter.
- **Mistakes I made.** I assisted with Boot for solving the assignments and his instruction is not difficult for me to understand it. Meaning like the concept is close to me, but I don't have free mind or creativity exploring or using it.
- **How I solved them.** Instruction on assignment is OK, but further explanation by boots helps me a lot.
- **What I need to review.** I need to do more exercise on this topic.

## Appendix A — Boots walkthrough

1. **Combine the tuples.** Both `originals` and `backups` are ordered collections. The `+` operator joins them into a single tuple.

   ```python
   morning_tasks = ("wake up", "brush teeth")
   evening_tasks = ("read", "sleep")
   all_tasks = morning_tasks + evening_tasks
   # ("wake up", "brush teeth", "read", "sleep")
   ```

2. **Transform every item with `map()` and `lambda`.** The lambda takes one word and returns its uppercase version. `map()` applies that function to every item as the iterator is consumed.

   ```python
   words = ("hello", "world")
   upper_words = map(lambda word: word.upper(), words)
   ```

3. **Remove unwanted items with `filter()`.** Think of the predicate as a sieve. A true result keeps the item and a false result drops it. Use `not item.isdigit()` to keep strings that contain something other than digits, as well as empty strings. A `map()` iterator can be passed directly to `filter()`.

   ```python
   items = ("cat", "123", "dog")
   valid_items = filter(lambda item: not item.isdigit(), items)
   # Yields "cat" and "dog"
   ```

4. **Convert the filtered result to a set.** This consumes the iterator and removes duplicate documents. Boots suggested saving the filtered iterator in a variable or passing it directly to `set()`, then returning the result and running the tests.

   ```python
   valid_items = filter(lambda item: not item.isdigit(), items)
   unique_items = set(valid_items)
   ```

In the supplied conversation, Boots reported that the tests passed and recapped the four steps. Boots said the exercise was ready to submit.

## Appendix B — Python reference notes

### 5.4. Sets

Use curly braces for a nonempty set and `set()` for an empty set. The expression `{}` creates an empty dictionary. Iteration and display order can vary because sets are unordered.

```pycon
>>> basket = {'apple', 'orange', 'apple', 'pear', 'orange', 'banana'}
>>> print(basket)
{'orange', 'banana', 'pear', 'apple'}
>>> 'orange' in basket
True
>>> 'crabgrass' in basket
False
>>> a = set('abracadabra')
>>> b = set('alacazam')
>>> a  # Unique letters in a
{'a', 'r', 'b', 'c', 'd'}
>>> a - b  # Difference
{'r', 'd', 'b'}
>>> a | b  # Union
{'a', 'c', 'r', 'd', 'b', 'm', 'z', 'l'}
>>> a & b  # Intersection
{'a', 'c'}
>>> a ^ b  # Symmetric difference
{'r', 'd', 'b', 'm', 'z', 'l'}
```

Set comprehensions build sets from iterable inputs. The second example uses unpacking in a comprehension, which requires Python 3.15 or later.

```pycon
>>> a = {x for x in 'abracadabra' if x not in 'abc'}
>>> a
{'r', 'd'}
>>> fruits = [{'apple', 'avocado', 'apricot'}, {'banana', 'blueberry'}]
>>> {*fruit for fruit in fruits}
{'blueberry', 'banana', 'avocado', 'apple', 'apricot'}
```

### `str.isdigit()`

This method returns `True` when the string is nonempty and every character is a Unicode digit with `Numeric_Type=Digit` or `Numeric_Type=Decimal`. This includes decimal digits, compatibility superscript digits, and digits that cannot form base-10 numbers, such as Kharosthi digits.

```pycon
>>> '0123456789'.isdigit()
True
>>> '٠١٢٣٤٥٦٧٨٩'.isdigit()  # Arabic-Indic digits zero to nine
True
>>> '⅕'.isdigit()  # Vulgar fraction one fifth
False
>>> '²'.isdecimal(), '²'.isdigit(), '²'.isnumeric()
(False, True, True)
```

See also `str.isdecimal()` and `str.isnumeric()`.

## Appendix C — Supplied review notes

The pasted review reported the following findings about the lecture notes.

- **Technical accuracy.** It checked tuple concatenation, `map()`, `filter()`, lambdas, string methods, sets, lazy iteration, and the `TypeError` from applying `len()` to a filter object.
- **Lesson alignment.** It identified the four-step workflow and the multiline formatting of nested calls.
- **Syntax and output.** It checked the examples and expected set contents, accounting for unordered output.
- **Scope.** It identified the programming snippets as examples and the scientific applications as supplementary.
- **Coverage and formatting.** It found the core concepts covered, with deduplication repeated for reinforcement, and checked the headings, lists, and fenced code blocks.
