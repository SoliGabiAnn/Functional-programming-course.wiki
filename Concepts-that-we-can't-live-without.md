# Main concepts of functional programming
If we want to focus on 'what to solve?' instead 'how to solve?', different set of rules is needed than in declarative programming.
## Pure functions
First concept that already sounds a little bit mysterious. Someone may that we are drawing parallel to form of husbandry, which wouldn't be that far from truth.
In simple terms for every function that is created, all its actions are fully deterministic. So  we want our function to always give same output for same input and to be immutable. This means that it won't affect anything in program execept input/output stream.

## Recursion
Functional programming doesn't recognise 'for' and 'while' loops, all need for iteration should be solved through recursion.
`fib(n)
    if (n <= 1) # End condition
        return 1;
    else
        return fib(n - 1) + fib(n - 2); #Same function call`
