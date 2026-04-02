# Python Interview Questions

> Top 50 Python questions for DS/ML roles. Focus: data structures, OOP, performance, and ML-specific patterns.

---

## Data Types and Structures

**Q1. What is the difference between a list and a tuple?**
List: mutable, ordered, allows duplicates. Tuple: immutable, ordered, slightly faster, hashable (can be dict key/set element). Use tuples for fixed data (coordinates, RGB), lists for collections you'll modify.

**Q2. How does a Python dictionary work internally?**
Hash table. Key → hash function → bucket index. Lookup is O(1) average, O(n) worst case (hash collisions). From Python 3.7+, insertion order is preserved. Keys must be hashable (immutable).

**Q3. What is the difference between a list and a generator?**
List: stores all elements in memory. Generator: lazily evaluates — yields one item at a time. Generator uses constant memory regardless of size. Use generators for large datasets. `sum(x**2 for x in range(1_000_000))` is memory-efficient.

**Q4. What is the GIL (Global Interpreter Lock)?**
CPython mechanism that allows only one thread to execute Python bytecode at a time. Prevents true parallelism for CPU-bound tasks. Workaround: multiprocessing (separate processes, no GIL), or use NumPy/pandas (release GIL for C operations). For I/O-bound tasks, threading still works.

**Q5. What is the difference between `==` and `is`?**
`==` checks value equality. `is` checks identity (same object in memory). `a = [1,2]; b = [1,2]; a == b` is True, `a is b` is False. Exception: small integers (-5 to 256) and short strings are cached, so `a = 5; b = 5; a is b` is True.

---

## Functions and OOP

**Q6. What are *args and **kwargs?**
`*args`: accepts any number of positional arguments as a tuple. `**kwargs`: accepts any number of keyword arguments as a dict. Useful for wrapper functions and variable-argument APIs.

**Q7. What is a decorator? Write a simple caching decorator.**

```python
def cache(func):
    memo = {}
    def wrapper(*args):
        if args not in memo:
            memo[args] = func(*args)
        return memo[args]
    return wrapper

@cache
def fib(n):
    return n if n <= 1 else fib(n-1) + fib(n-2)
```

**Q8. What is the difference between @staticmethod, @classmethod, and instance methods?**
Instance method: takes `self`, accesses instance data. Class method: takes `cls`, accesses/modifies class-level data (factory methods). Static method: takes neither, utility function logically grouped in the class.

**Q9. Explain multiple inheritance and the MRO (Method Resolution Order).**
Python supports multiple inheritance. MRO determines which method to call when multiple base classes define the same method. Python uses C3 linearisation. `ClassName.__mro__` shows the order. `super()` follows MRO.

**Q10. What is a context manager? Write one.**

```python
class FileManager:
    def __init__(self, path, mode):
        self.path = path
        self.mode = mode
    def __enter__(self):
        self.file = open(self.path, self.mode)
        return self.file
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.file.close()
        return False  # don't suppress exceptions

with FileManager('data.txt', 'r') as f:
    content = f.read()
```

---

## Performance and Memory

**Q11. How do you profile Python code?**
`cProfile` for function-level profiling: `python -m cProfile script.py`. `line_profiler` for line-by-line. `memory_profiler` for memory usage. In Jupyter: `%timeit`, `%prun`, `%%time`.

**Q12. What is the difference between deep copy and shallow copy?**
Shallow copy: copies outer object, references same inner objects. Deep copy: recursively copies all nested objects. `import copy; copy.copy()` vs `copy.deepcopy()`. For lists: `a.copy()` or `a[:]` = shallow.

---

## ML-Specific Python

**Q13. Why does Python pass objects by reference? How does this affect ML code?**
Python passes object references. For mutable objects (lists, arrays), modifications inside a function affect the original. Common bug: modifying a DataFrame inside a function modifies the caller's DataFrame. Fix: pass a copy — `df.copy()`.

**Q14. How do you write memory-efficient data loading for ML?**
Use generators for batch loading: `yield batch` instead of loading all data. HuggingFace `datasets` library with `streaming=True`. Pandas `chunksize` parameter in `read_csv()`. Use `float32` instead of `float64` where precision allows.

**Q15. What is list comprehension? When is it better/worse than a for loop?**
Better: cleaner, often faster (single bytecode operation). Worse: complex logic (use regular loop for readability), very large lists (use generator). Rule: if it fits in one clear line, use comprehension.

---

*Questions 16–50 coming soon — covering: itertools, functools, async/await, type hints, testing (pytest), packaging (setup.py), pandas performance tricks, numpy vectorisation, multiprocessing for ML data loading.*
