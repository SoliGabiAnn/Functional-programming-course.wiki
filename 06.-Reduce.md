## functools.reduce(function, iterable, [initial, ]/)
It reduces iterable to a single value or variable. If initial value exists, it would be placed at the beginning of iterable. Also if iterable has only one element, than this element is returned. <br> 
As you can see, this is perfect for merging or performing mathematical operations.<br><br>
Example of usage on numbers:
```python
from functools import reduce

numbers = [1, 2, 3, 4, 5]

initial_value = 10

product = reduce(lambda x, y: x * y, numbers, initial_value)
```
Result : `10*1*2*3*4*5` <br>

```python
from functools import reduce

words = ["Hello", " ", "World"]

sentence = reduce(lambda x, y: x + y, words)
```
Result: `Hello world`



  