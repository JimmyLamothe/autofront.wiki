# Routes

A route creates a connection between a web link and your function or script. When you click on the link, your function or script will run. You can create different kinds of routes depending on your needs, as explained below. 

## Functions

The most basic syntax creates a route to a function with no arguments:

```python
autofront.create_route(my_function)
```

This is what you'll see in the browser once you start the server:
<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki_images/Example%201%20Pre%20Cropped.png" width="500">

Clicking on the link is equivalent to running the following python code:

```python
my_function()
```

Any print calls will be displayed in the browser. Any return value will also be displayed in string form.
<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki_images/Example%201%20Post%20Cropped.png" width="500">

## Scripts

You can create a route to a script using its filename:

```python
autofront.create_route('my_script.py')
```
This is equivalent to typing the following in your terminal or shell:
```
python my_script.py
```
The script will be executed using the subprocess module.

The script should typically be in the same directory as the autofront script you are writing, but you can specify a complete filepath if it can run properly when executed from outside its directory.

```python
autofront.create_route('path/to/my_script.py')
```

Autofront should automatically detect that a filepath is pointing to a script. If detection fails for any reason, try adding the script kwarg to create_route:
```python
autofront.create_route('my_script.py', script=True)
```

## Titles

You can change the displayed name of your function or script using the title kwarg:

```python
autofront.create_route('path_to/my_script.py', title='My script')
```
<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki_images/Example%205%20Cropped.png" width="400">

If you are creating two routes pointing to the same function, you have to give them different names with the title kwarg.


## Fixed arguments

If your function call requires fixed arguments, add them to create_route:

```python
autofront.create_route(my_fixed_function, 'foo', 25, kwarg1=True, kwarg2=False)
```

This will execute the following function call:

```python
my_function('foo', 25, kwarg1=True, kwarg2=False)
```

If you want to create a route to the same function or script with different arguments, you have to specify a different title for at least one:

```python
autofront.create_route(my_fixed_function, 'foo', title='my_fixed_function(foo)')
autofront.create_route(my_fixed_function, 'bar', title='my_fixed_function(bar)')
```


## Live arguments

If you need to choose arguments at runtime, use the live=True keyword argument.

```python
autofront.create_route(my_live_function, live=True)
```

This will let you input your arguments in the browser.

<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki_images/Example%202%20Pre%20Cropped.png" width="500">

Input them just as you would in python, separated by commas. They will be interpreted as strings. If you need other basic types, see the type indication section below. 

<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki_images/Example%202%20Filled%20Cropped.png" width="500">

The function will be run with the arguments you input at runtime. This could be the result:

<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki_images/Example%202%20Post%20Cropped.png" width="500">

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

<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki_images/Example%203%20Pre%20Cropped.png" width="500">

The fixed args will be displayed before the live arg entry box. The fixed kwargs will be taken into account even though they are not displayed. You can overwrite them with your live kwargs if needed.

<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki_images/Example%203%20Filled%20Cropped.png" width="550">

The function will be run with the fixed and live arguments combined.

<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki_images/Example%203%20Post%20Cropped.png" width="500">

## Script arguments

If your script requires command line arguments, these can be fixed or input live, using the same syntax as for functions.

For fixed arguments:
```
autofront.create_route('path_to/my_script_args.py', 'fixed_arg')
```
This is equivalent to typing the following in your terminal or shell:
```
python path_to/my_script.py fixed_arg
```
For live arguments:
```
autofront.create_route('path_to/my_script_args.py', live=True)
```
For a mix of fixed and live arguments:
```
autofront.create_route('path_to/my_script_args.py', 'fixed_arg', live=True)
```
When entering live command-line arguments, the standard syntax is to separate them with spaces, just as you would on the command line. Separating them with commas is also supported to simplify things for the user.

<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki_images/Example%206.png" width="500">

## Type indications

If you need to specify the type of the arguments you input at runtime, it's possible to do so using type indications. Every argument must be immediately preceded by the type and a colon. Keys and values in dicts must be separated by a colon with spaces around it.

The following basic types are implemented:
```
bool - str - int - float - complex - list - tuple - dict
```
For example, the following args and kwarg:                                                      
```
True, [3, '4'], foo={'bar' : (3.4, 4)}                                             
```
should be input as:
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

Type indications haven't been extensively tested and the code might be more prone to bugs.

## Input functions and scripts

Functions and scripts using input calls are created normally:
```python
autofront.create_route(my_input_function)
autofront.create_route('path_to/my_input_script.py')
```

The builtin input function is replaced by a version that gets user input in the browser:

<img src="https://github.com/JimmyLamothe/autofront/blob/master/wiki_images/Example%204%20Cropped.png" width="500">

Once the user types in the input, the function or script resolves normally.

## Functions and scripts without input calls

The default program flow is designed to accept possible input calls. If you are 100% sure your function or script will not use input calls, you can speed up execution by specifying the join kwarg. Set it to True if you want to let it finish executing before returning to the main page, or to False if you need it to keep running in the background, as explained below. For example:

```python
autofront.create_route(my_function, join=True)
```

## Background functions and scripts

By default, autofront waits for a function or script to finish. But if your route is meant to keep running in the background, set the join kwarg to False:

```python
autofront.create_route(my_background_function, join=False)
autofront.create_route('path_to/my_background_script.py', join=False)
```
Autofront uses the multiprocessing module to execute functions and scripts. The join kwarg tells the parent process to wait until the child process has terminated before continuing. By setting it to False, the child process keeps running in the background while you can run other routes normally.

WARNING: If your function or script uses input calls, you cannot leave it running in the background, as specifying the join kwarg bypasses the usual program flow which checks for user input. Doing so will make your function time out as it waits for input that will never come.

## Timeout value

If a function or script hangs or you want a background function to stop after a certain number of seconds, use the timeout kwarg:

```python
autofront.create_route(my_background_function, join=False, timeout=300)
autofront.create_route('path_to/my_hanging_script.py', timeout=5)
```

By default, all scripts and functions are set to timeout after 30 seconds. This can be modified for each route with the timeout option or as a default value when initializing the server. See [Server options](https://github.com/JimmyLamothe/autofront/wiki/Server-options) for more information.

See [Examples and tests](https://github.com/JimmyLamothe/autofront/wiki/Examples-and-tests) to discover the test suite and more complete examples of route syntax.