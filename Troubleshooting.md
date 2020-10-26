Since autofront is sill in early alpha, most common errors and solutions aren't known yet. They'll be added to this section as they are raised.

# Problem : Autofront exits without doing anything

## Diagnostic:
This is normally a multiprocessing issue. All autofront's main functions (initialize, create_route and run) must only run when they are called in the main process. There is a check in each function to return immediately if it detects it is being called from a child process. If this check triggers a false positive when running in the main process, autofront will simply exit with no output or error message. This most often happens if the 'main_process_pid.txt' file in the local autofront directory has not been deleted on program exit.

## Solution:
You can clear all local files from a python shell with the following code:
```
import autofront
autofront.utilities.clear_local_files()
```
You should not add the clear_local_file command to your own autofront script, because it will be called by all child processes and will cause bugs. Only run it from a python shell when you encounter this problem.

Future versions of autofront should change the main process detection to use a format that can't exist past program runtime instead of a file.