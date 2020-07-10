# Routes

## Functions

The most basic syntax creates a route to a function with no arguments:

```python
autofront.create_route(my_function)
```

This is what you'll see in the browser once you start the server:

<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki/Example%201%20Pre.png" width="500">

Clicking on the link is equivalent to running the following python code:

```python
my_function()
```

Any print calls will be displayed in the browser. Any return value will also be displayed in string form.

<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki/Example%201%20Post.png" width="500">

## Scripts

You can create a route to a script using its filepath:

```python
autofront.create_route('path_to/my_script.py')
```
This is equivalent to typing the following in your terminal or shell:
```
python path_to/my_script.py
```
The script will be executed using the Subprocess module.

Autofront should automatically detect that a filepath is pointing to a script. If detection fails for any reason, you can try adding the script kwarg to create_route:
```python
autofront.create_route('path_to/my_script.py', script=True)
```

## Fixed arguments

If your function call requires fixed arguments, add them to create_route after your function:

```python
autofront.create_route(my_fixed_function, 'foo', 25, kwarg1=True, kwarg2=False)
```

This will execute the following function call:

```python
my_function('foo', 25, kwarg1=True, kwarg2=False)
```

## Live arguments

If you need to choose arguments at runtime, use the live=True keyword argument.

```python
autofront.create_route(my_live_function, live=True)
```

This will let you input your arguments in the browser.

<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki/Example%202%20Pre.png" width="500">

Input them just as you would in regular python code, separated by commas. They will be interpreted as strings. If you need other basic types, see the type indication section below. 

![Example 2 Filled](https://github.com/JimmyLamothe/autofront/blob/master/wiki/Example%202%20Filled.png)

The function will be run with the arguments you input at runtime. Here is an example of a possible output.

![Example 2 Post](https://github.com/JimmyLamothe/autofront/blob/master/wiki/Example%202%20Post.png)

## Mixed arguments

You can also use a mix of fixed and live arguments by combining both methods. For example, if your function takes 4 arguments:

```
def my_mixed_function(arg1, arg2, kwarg1=None, kwarg2=None):
    print('Here are my args')
    return [arg1, arg2, kwarg1, kwarg2]
```

You can specify some at route creation and enter the others live:

```
autofront.create_route(my_mixed_function, foo, kwarg1='foobar')
```

This will be the output in the browser:

![Example 3 Pre](https://github.com/JimmyLamothe/autofront/blob/master/wiki/Example%203%20Pre.png)

The fixed args will be displayed before the live arg entry box. The fixed kwargs will be taken into account even though they are not displayed. You can overwrite them if needed.

![Example 3 Filled](https://github.com/JimmyLamothe/autofront/blob/master/wiki/Example%203%20Filled.png)

The function will be run with the fixed and live arguments combined.

![Example 3 Post](https://github.com/JimmyLamothe/autofront/blob/master/wiki/Example%203%20Post.png)

## Script arguments

If your script requires command line arguments, these can be baked in or input live, using the same syntax as for functions.

For fixed arguments:
```
autofront.create_route('path_to/my_script_args.py', 'fixed_arg', script=True)
```
This is equivalent to typing the following in your terminal or shell:
```
python path_to/my_script.py fixed_arg
```
For live arguments:
```
autofront.create_route('path_to/my_script_args.py', script=True, live=True)
```
For a mix of fixed and live arguments:
```
autofront.create_route('path_to/my_script_args.py', 'fixed_arg', script=True, live=True)
```

## Type indications

If you need to specify the type of the arguments you input at runtime, it's possible to do so using type indications. Every argument must be immediately preceded by the type and a colon. Keys and values in dicts must be separated by a colon with spaces around it.

The following basic types are implemented:
```
bool - str - int - float - complex - list - tuple - dict
```
The following args and kwarg:                                                      
```
True, [3, '4'], foo={'bar' : (3.4, 4)}                                             
```
must be input as:
```
bool:True, list:[int:3, str:4], str:foo = dict:{str:bar : tuple:(float:3.4, int:4)}
```
Make sure to open and close all lists, tuples and dicts as usual.

Commas ',' and equal signs '=' must be escaped with a backslash if used inside a string argument. For example:

```
str:comma\, equal\=sign
```
will be parsed as 'comma, equal=sign'.

To create a route with type indications:
```python
autofront.create_route(my_typed_function, live=True, typed=True)
```

Type indications are very much in alpha and the code might be more prone to bugs. It's anticipated to be a niche feature (functions requiring live user input typically receive strings which they interpret themselves), but more development resources will be devoted to this feature if it proves popular.

## Browser exceptions

By default, runtime exceptions are caught and displayed in the browser in the same way as print calls and return values. It's also possible to raise them as usual with a keyword argument when starting the server.

Another possibility is to add a route to your page allowing you to switch this functionality live, using the following syntax:
```
autofront.create_route(autofront.utilities.browser_exceptions)
```
This will create a route to a global switch allowing you to turn this behavior on or off.