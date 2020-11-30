Since autofront is sill in early alpha, most common errors and solutions aren't known yet. They'll be added to this section as they are raised.

# Problem : Autofront exits without doing anything

## Diagnostic:
This is normally a multiprocessing issue. All autofront's main functions (initialize, create_route and run) must only run when they are called in the main process. There is a check in each function to return immediately if it detects it is being called from a child process. If this check triggers a false positive when running in the main process, autofront will simply exit with no output or error message. This most often happens if you try to start a second instance of an autofront server without closing the first one, or if the ```main_process_pid.txt``` file in the local autofront directory has not been deleted on program exit.

## Solution 1:
Make sure only one instance of autofront is running. You can shut down the server you want to close using Ctrl-C.

## Solution 2:
Try clearing all local files (including ```main_process_pid.txt```) from a python shell with the following code:
```
import autofront
autofront.utilities.clear_local_files()
```
You should not add the clear_local_file command to your own autofront script, because it will be called by all child processes and will cause bugs. Only run it from a python shell when you encounter this problem.

Future versions of autofront should change the main process detection to use a format that can't exist past program runtime instead of a file, which should stop this problem completely.

# Problem:
The custom template folder doesn't load

## Diagnostic:
In the current version, the full path to the custom templates folder must be entered when initializing the server.

## Solution:
Specify the full path to the custom templates folder when initializing. You can get it by typing by navigating to the folder and typing ```pwd``` in the terminal window for Mac or Linux, or by simply looking at the prompt in Windows Command Prompt. Here is a typical full path for Mac or Linux:
```python
autofront.initialize(my_function, template_folder='/Users/JoeSchmo/Programming/project/templates')
```

# Problem:
The function doesn't run properly

## Diagnostic:
This could be caused by a number of issues and it's possible your function is not compatible with this version of autofront. It's still worth making sure you've used the proper keyword arguments when creating your route.

## Solution:
Try to the find the most similar function to yours in the [Examples and tests](https://github.com/JimmyLamothe/autofront/wiki/Examples-and-tests) section. Make sure you've used the same syntax and kwargs when creating your own route.