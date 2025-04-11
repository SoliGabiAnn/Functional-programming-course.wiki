**Decorators** are a programming design pattern, allowing dynamic modification of function behavior, without modifying its body. In practice, they are a tool for quickly wrapping functions in higher order functions. Decorators can take arguments

### Why use it?
They are a way of implementing Composition. Common function behaviors can be implemented as decorators and added to new functions when defining them, without repeating code.


## Examples
### Simple Decorator
```python
def simple_decorator(func):
    def wrapper():
        print("Something is happening before the function is called.")
        func()
        print("Something is happening after the function is called.")
    return wrapper

@simple_decorator
def say_hello():
    print("Hello!")

say_hello()
```
`say_hello` has been wrapped in the `simple_decorator` decorator. The code returns
```
Something is happening before the function is called.
Hello!
Something is happening after the function is called.
```
***
### Decorator with an argument
```python
def repeat(num_times):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(num_times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(num_times=3)
def greet(name):
    print(f"Hello {name}")

greet("Alice")
```
This code repeats "Hello Alice" three times, as specified in the decorator argument.
***
### Timing Decorator
```python
import time

def timer(func):
    def wrapper(*args, **kwargs):
        start_time = time.perf_counter()
        result = func(*args, **kwargs)
        end_time = time.perf_counter()
        print(f"Function {func.__name__} took {end_time - start_time:.4f} seconds")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(2)

slow_function()
``` 
This decorator measures how long our function was executing.