## `map(func[Callable], data[Iterable])`
`map` function takes two arguments: the callable that is executed on the data provided in the second argument. It returns a **Generator** object that contains the inputted data transformed by the inputted function. 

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

## itertools.starmap(func[Callable], data[iterable])
Overall it fulfills similar action as map, but for different types of function and data. It usual usecase is when called function can take tuples as an argument. So when `map()` is `function(a)`, than `itertools.starmap()` is `function(*c)` The callable argument will then take all elements of tuples as its arguments and return one result per one tuple.

```python
import itertools

def multiply(x, y):
    return x * y

data = [(2, 3), (4, 5), (6, 7)] # List of tuples

result = itertools.starmap(multiply, data)
print(list(result))  # [6, 20, 42]
```
