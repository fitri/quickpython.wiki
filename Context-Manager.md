# Introduction to Context Managers

Context managers is the most efficient way of managing python resources, we can set open method which will initialized the resources and once we done any process we can directly exit and context managers will automatically close down the resources. This is very useful to handle program with huge memory along with generator.

[Resources](https://pymotw.com/2/contents.html)

# The Function without Context Managers

# Built-in Context Manager Object

# Normal Generator Function 

In order to create context manager with decorator, we need to use the function generator. In here define a simple function generator which will take value of n and generate string based on the count value until n is reach.

```python
def function_generator(n):
    for i in range(n+1):
        yield (f'Line number: {i}')
```

# Creating Context Manager with Class

# Context Manager with Decorator 