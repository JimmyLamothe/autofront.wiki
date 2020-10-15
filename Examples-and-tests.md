Examples of all the types of routes explained in the [creating routes](https://github.com/JimmyLamothe/autofront/wiki/) section can be found in the [tests](https://github.com/JimmyLamothe/autofront/tree/master/autofront/tests) folder in the github repository. The main test file is ```autotest.py```. Most of the functions it imports and tests can be found in ```simple_functions.py```. You can donwload this folder and execute the tests yourself to get a better understanding of how autofront works. It's also included in the distribution if you know where to find it on your system (typically in your virtual environment in ```lib/pythonx.x/site-packages/autofront/tests```).

While autofront attempts to accomodate a wide range of needs, a typical user wanting to use it as a remote control and display for a project might only ever need the simplest route:

```autofront.create_route(my_function)```

The following links explain the required inputs and expected outputs for each test.

[Main Test Suite](https://github.com/JimmyLamothe/autofront/wiki/Test-Suite)