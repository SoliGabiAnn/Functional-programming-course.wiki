Seeing this title you may think 'Oh! I'm on the wrong page.' You are in the right place, but we are not going to try creating new timeless music piece.<br>
Let's start from the beginning. While writing functional programs one naturally will accumulate whole library of functions. In this case next most rational step is to use already existing functions to create new ones and that exactly is composing.<br>
```python
# Example functions
def double(x):
    return x * 2

def increment(x):
    return x + 1

# Compose functions: h(x) = double(increment(x))
h = compose(double, increment)

# Test
print(h(3))  # (3 + 1) * 2 = 8

```
## We are in quite a pickle...
In python we don't have ready to go implementation, but we can do this in few ways depending on what way need.
<br> 
### Most intuitive
```python
def compose(g, f): #arguments are two functions
    def h(x):
        return g(f(x))
    return h
```
### Taking in more than two functions
```python
def compose(*callables):
    def composition(x):
        for callable in callables:
            x = callable(x)
        return x
    return composition
```
<br>
If we want to do it cleaner way, functools.reduce can be used.

```python
from functools import reduce

def apply(x, f): 
    return f(x) 

def compose(*callables):
    return lambda x: reduce(apply, callables, x)
```

 