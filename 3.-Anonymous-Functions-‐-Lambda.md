Anonymous function are a vital tool for creating functional code. Basically, they are a way of defining inline functions without defining them under a variable (name). They are implemented with lambda expressions. Nearly all (if not all) functions rely on them. 

## `lambda arg1, arg2, ..., argN: expression`
It can have any number of arguments, defined as "arg1, arg2" etc. They can be then used in the expression part, which holds the body of our function. Lambda is a Callable, so if assigned to a variable, it can be called like a regular function. 

### Why use it?
Sometimes, a small function that is used only once is needed, a lambda expression is perfect for that job. Lambdas can be also used as a way to compose outputs of multiple functions. 

## Examples
### Simple Lambda
```python
add = lambda x, y: x + y
print(add(3, 5))  # Output: 8
```
Here, the lambda is used as a shorthand for defining a non-anonymous function. Counterintuitively, lambdas can be assigned to a variable, for the sake of one-line function defining.
***
### Lambda in `sorted`
```python
words = ['banana', 'apple', 'cherry']
words_sorted = sorted(words, key=lambda word: len(word))
print(words_sorted)  # Output: ['apple', 'banana', 'cherry']
```
Here, the lambda is used as an argument for `sorted` function. It will sort the list by the values returned by lambda, in this case the word lengths.

***
### Lambda in tkinker
```python
import tkinter as tk

root = tk.Tk()
button = tk.Button(root, text="Click me", command=lambda: print("Hello!"))
button.pack()
root.mainloop()
```
Here, the lambda is used in tkinker GUI library, defining an inline function to run on a press of a button.
***