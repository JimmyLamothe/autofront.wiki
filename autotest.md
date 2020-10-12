## Test suite
```autotest.py``` is the main test suite for autofront. It's also a good reference for the syntax used in different routes. If you're having trouble creating a route, the first step should probably be to find a similar route in autotest and make sure it works on your system. If it does, check to make sure you've followed the same syntax in creating your route.

If you're having problems running routes in general, the first step should be to make sure ```autotest.py``` runs correctly on your system. Here is the required input (if any) and the expected output for each route created by the test suite.

### Basic route to function

```
autofront.create_route(foo) #Expected output: bar
autofront.create_route(bar) #Expected output: foo
```
This is the basic syntax used to execute a function that requires no arguments at all. Both functions use print calls and return nothing.

### Basic route to function with fixed arguments
```
autofront.create_route(foo_args, 'arg1', 'arg2', kwarg1='Surprise!', kwarg2='Aha!')
# Expected output: 'arg1 arg2 Surprise! Aha!'
```
Use this syntax to run a function using the same arguments each time. Start with the function itself, then the positional arguments in order, then the keyword arguments in any order.

### Return value test
```
autofront.create_route(return_value)
# Expected output: 'Return value: foo'
```
This also follows the basic syntax, but the output comes from the return value instead of a print call.

### Basic route to script
```
autofront.create_route('simple_script.py')
# Expected output:
# '__main__'
# local script filepath
# 'It works!'
```
This is the basic syntax used to run a script with no command line arguments. It should output its __name__ attribute (which should be '__main__'), its __file__ attribute (which should point to the autofront local directory), and finally a success message ('It works!').

### Basic route to script with fixed arguments
```
autofront.create_route('simple_script_args.py', 'foo', 'bar', 'foobar')
# Expected output:
# 'It works!'
# 'Here are your args:'
# 'foo'
# 'bar'
# 'foobar'
```
Use this syntax to run a script with the same fixed command-line arguments every time. Start with the script path, then the command-line arguments in order. If your script is not in the same directory, you'll need to specify the full absolute or relative path.

### Title syntax for duplicate functions and scripts
```
autofront.create_route('simple_script_args.py', link='forgotargs',
		       title='simple_script_args.py without args')
# Expected output:
# 'It works!'
# 'But you forgot the args'
```
This points to the same script as the previous route. Routes pointing to the same script or function must be differentiated using the 'link' and 'title' keyword argument. 'link' will specify the unique url created bt the flask server, and 'title' will be the text used to identify the function in the browser.

### Route to test proper import behavior
```
autofront.create_route('import_script.py')
# Expected output:
# System path (starts with the 'autotest.py' directory, followed by the autofront local directory
# Current working directory (where 'autotest.py' is located)
# __file__ (should be in the autofront local directory)
```
