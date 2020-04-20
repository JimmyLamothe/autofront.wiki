# Usage

## Basic

The most basic syntax creates a route to a function with no arguments:

```python
autofront.create_route(my_function)
```
Clicking on the link is equivalent to running the following python code:

```python
my_function()
```
Any print calls will be displayed in the browser window. Any return value will also be displayed in string format.

## Fixed arguments

If your function call requires fixed arguments, you can specify them following your function:

```python
autofront.create_route(my_function, arg1, arg2, kwarg1=True, kwarg2=False)
```

This is equivalent to the following code:

```python
my_function(arg1, arg2, kwarg1=True, kwarg2=False)
```

## Live arguments

If you need to choose arguments at runtime, use the live=True keyword argument.

```python
autofront.create_route(my_function, live=True)
```

This will let you input your arguments in the browser.



Input them just as you would in regular python code, separated by commas. They will be interpreted as strings. If you need other basic types, see below. 