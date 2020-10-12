Examples of all the types of routes explained in the [creating routes](https://github.com/JimmyLamothe/autofront/wiki/) section can be found in the [tests](https://github.com/JimmyLamothe/autofront/tree/master/autofront/tests) folder in the github repository. The main test file is ```autotest.py```. Most of the functions it imports and tests can be found in ```simple_functions.py```. You can donwload this folder and execute the tests yourself to get a better understanding of how Autofront works.

While autofront attempts to accomodate a wide range of needs, a typical user wanting to use it as a remote control and display for another project might only ever need the simplest route:

```autofront.create_route(my_function)```