## `filter(func[Callable], data[Iterable])`
`filter` function takes two arguments: the callable that is used as a filtering condition, which should return a boolean (True/False) and the data Iterable to be filtered. It returns a **Generator** object that contains the inputted data with values matching the condition of the first argument filtered out.

### Why use it?
A deeply nested loop, that has a lot of boilerplate code can be simplified into a one-liner.
```python
numbers = [1,2,3,4,5,6,7]
evens = []
for num in numbers:
    if num % 2 == 0:
        evens.append(num)

print(evens)  # Output: [2, 4, 6, 8]
```

```python
numbers = [1,2,3,4,5,6,7]
evens = list(filter(lambda x: x % 2 == 0, numbers))
```

The great thing about map is that it doesn't store the transformed data in memory, it returns a generator which produces the values on-the-fly.