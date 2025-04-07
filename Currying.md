**Currying** is a technique tightly knit with [Composing](https://github.com/SoliGabiAnn/Functional-programming-course/wiki/Composing) that works by creating [higher order functions](https://github.com/SoliGabiAnn/Functional-programming-course/wiki/2.-Concepts-that-we-can't-live-without#first-class-and-higher-order-functions) from functions taking multiple arguments.

For example, given a function called by f(a,b,c) we create a function that is called by f(a)(b)(c). Calling it incompletely, without all arguments returns a function that takes the missing arguments.

### Why use it?
Currying is an amazing thing to use when writing declarative code. It can be used to pre-fill some arguments, without the need to fill them all immediately. It's especially nice when you treat functions as [First Class Citizens](https://github.com/SoliGabiAnn/Functional-programming-course/wiki/2.-Concepts-that-we-can't-live-without#functions-as-first-class-citizens)

## Examples
```python
multiply = lambda a: lambda b: a * b
print(multiply(5,2))   # Output: 10
```

```python
multiply = lambda a: lambda b: a * b
double = multiply(2)  # Fix `a=2`, now `double(b)` waits for `b`
print(double(5))      # Output: 10
```

Both examples perform the same task, but the other implements currying to extract a function that describes the task it performs, which may be used later.


## Useful Snippets

### Autocurrying Python Code
```python
def curry(func):
    def curried(*args):
        if len(args) >= func.__code__.co_argcount:
            return func(*args)
        return lambda *more_args: curried(*(args + more_args))
    return curried

@curry
def add(a,b):
    return a+b

print(add(1)(2))  # 3
```
The following `curry` function is used as a [Decorator](https://brakuje.mi.linkacza.pomóżce) that can be used to curry any function.
