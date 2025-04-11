This python feature can make your life little easier (especially when using FP). <br>
## What is iterator?
Iterator is essentially an object representing a stream of data and returning one element at time. Its most important functionality is method called next, that returns next element of the stream or StopIteration exception when there is nothing more. Also we need to fulfil a requirement - object which is going to become iterator has to be iterable. In fact it's not really difficult, because any sequence type in python can be considered iterable.<br>
<br>
`Funfact` <br>
The for loop actually creates an iterator object and executes the next() method for each loop.
```python
for i in iter(obj): #this statemnts are eqivalent
    print(i)

for i in obj:
    print(i)
```
## Use cases
When iterator is used in our program, it can be later either materialised or unpacked into `list()` / `tuple()`
```python
L = [1, 2, 3] 
iterator = iter(L)
t = tuple(iterator) #materialising 
print(t) #(1, 2, 3)
```
Other built-in functions that support iterators are : `in`, `not in`, `min()`, `max()`.
### [itertools](https://docs.python.org/3/howto/functional.html#the-itertools-module)
In recent years I've heard people say 'If you need something, the python library for it probably already exists' and it also holds true in this case. Well... in a way because we're talking about python module. Many of you will probably find it very helpful, due to commonly used iterators and numerous combinations contained within.