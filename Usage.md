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

EXAMPLE 2 PRE - TO BE INSERTED

Input them just as you would in regular python code, separated by commas. They will be interpreted as strings. If you need other basic types, see the type indication section below. 

EXAMPLE 2 FILLED - TO BE INSERTED

The function will be run with the arguments you input at runtime. Here is an example of a possible output.

EXAMPLE 3 FILLED - TO BE INSERTED

## Mixed arguments

You can also use a mix of fixed and live arguments by combining both methods. For example, if your function takes 4 arguments:

```
def my_mixed_function(arg1, arg2, kwarg1=None, kwarg2=None):
    print('Here are my args')
    return [arg1, arg2, kwarg1, kwarg2]
```

You can specify some at route creation and enter the others live:

```
autofront.create_route(my_mixed_function, arg1, kwarg1=True)
```

This will be the output in the browser:

EXAMPLE 3 PRE - TO BE INSERTED

The baked-in args will be displayed before the live arg entry box. The baked-in kwargs will be taken into account even though they are not displayed. You can overwrite them if needed.

EXAMPLE 3 FILLED - TO BE INSERTED

The function will be run with the fixed and live arguments combined.

EXAMPLE 3 POST - TO BE INSERTED