If we want to focus on 'what to solve?' instead 'how to solve?', different set of rules is needed than in declarative programming. In all of this we need to remember that everyone is a bit of rulebreaker.
## Pure functions
First concept that already sounds a little bit mysterious.
In simple terms for every function that is created, all its actions are fully deterministic. So  we want our function to always give same output for same input and to be immutable. This means that it won't affect anything in program execept input/output stream.
```python
def addition(x,y): # pure function
    return x+y
```
```python
operationList=[]

def addition(x,y): # impure function
    operationList.append([add,x+y])
    return x+y
```
## Referential transparency
Sounds unclear? Not for long. This concept is direct product of function purity and in practice it is understood as ability to exchange any given function call with constant values.
```python
def area(radius):
    return pow(math.pi,2)*radius

circleArea1=area(4)   #It works both ways and gives same values
circleArea2= pow(math.pi,2)*4
```  

## Recursion
Functional programming doesn't recognise 'for' and 'while' loops, all need for iteration should be solved through recursion.
```python
def fib(n):
    if (n <= 1): # End condition
        return 1
    else:
        return fib(n - 1) + fib(n - 2); #Same function call
```
## Variable immutability
If we want to store some value or data, reassignment isn't even an option. In order to do this, a new variable should be defined to ensure that its value remains the same across all instances.


## First-class and High-order functions
We can discern two type of functions that are commonly used in this paradigm.
* First-class functions take variables as an input and return variables or data structres.
* HIgher-order ones take other functions as parameters and can return function.
