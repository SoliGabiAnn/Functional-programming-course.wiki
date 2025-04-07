## `filter(func[Callable], data[Iterable])`
`filter` function takes two arguments: the callable that is used as a filtering condition, which should return a boolean (True/False) and the data Iterable to be filtered. It returns a **Generator** object that contains the inputted data with values matching the condition of the first argument filtered out.

### Why use it?
Given a sample code with a for loop.
```python
names = ['Mary', 'Isla', 'Sam']

for i in range(len(names)):
    names[i] = hash(names[i])

print(names)
```

We can shorten it into:
```python
names = ['Mary', 'Isla', 'Sam']

secret_names = map(hash, names)
```

The great thing about map is that it doesn't store the transformed data in memory, it returns a generator which produces the values on-the-fly.