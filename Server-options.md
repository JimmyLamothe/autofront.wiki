# Server initialization

You can change server options by initializing autofront before creating your routes with ```autofront.initialize```.

NOTE: This must be done before creating any routes, otherwise all your routes will be cleared from memory. Creating your first route automatically runs ```autofront.initialize``` with default options if you have not done it manually.

## Top display

By default, autofront displays print calls and return values at the bottom of the page, after your routes. You can change this so the display is at the top of your page:

```python
autofront.initialize(top=True)
```

## Print exceptions

By default, autofront tries to display your routes' runtime exceptions in the browser. If you prefer exceptions to be displayed in the console, use the print_exceptions keyword argument:

```python
autofront.initialize(print_exceptions=False)
```

## Custom HTML templates

Users knowlegeable in HTML can customize autofront's basic template. Download ```functions.html``` from the Github repository and edit it to fit your needs. Consult Flask's [template documentation](https://flask.palletsprojects.com/en/1.1.x/tutorial/templates/) for more information. Custom templates must be named ```functions.html``` and should be placed in a ```templates``` directory inside your main project directory.

To activate a custom template, use the template_folder keyword argument to specify the full absolute path to your templates directory:

```python
autofront.initialize(template_folder='/full/path/to/templates') 
```

## Custom CSS and Javascript

It's also possible to customize autofront's CSS options. Download ```main.css``` and edit it to fit your needs. Put it in a
folder called 'CSS' in a folder called 'static' in your main project. This should be your file structure:

```
my_project/static/CSS/main.css
```
Use the static_folder keyword argument to point to your 'static' path when initializing the server:

```python
autofront.initialize(static_folder='/full/path/to/static')
```

NOTE: Presently, simply giving the relative path works for static, but not for templates. In future versions this should eventually work for both.

You can also create other CSS and Javascript files and point to them in a custom HTML template. This is explained in the [Flask docs](https://flask.palletsprojects.com/en/1.1.x/#user-s-guide) and is left to experienced developers to figure out for themselves. All files must be in the static folder and be linked in the custom ```functions.html``` file. You will also need to link to them in a custom ```browser_input.html``` file if you use input calls. If you simply modify the ```main.css``` file, the changes will update automatically.

NOTE: When modifying CSS, many browsers keep the original CSS file in cache and won't display your changes. You might have to clear your browser cache to see changes, or use a different browser.

## Timeout and worker limit options

Autofront uses the multiprocessing module to run functions and scripts in child processes called workers. For safety reasons, functions and scripts are stopped automatically if they time out or too many processes are running at once. By default, functions time out after 60 seconds and there is a limit of 20 active workers. If these values are too low (for example, if you have a function with a long running time or need to run many background processes) or too high (perhaps the server slows down and becomes unresponsive), you can change them in the server options:

```python
autofront.initialize(timeout=5, worker_limit=10)
```
You can also change the timeout value for individual routes, see [Creating routes - Timeout values](https://github.com/JimmyLamothe/autofront/wiki/Creating-routes#timeout-value).


## Multiple server options

Only initialize autofront once. If you need to modify more than one keyword argument, do so in the same function call.

```python
autofront.initialize(template_folder='my_project/template', static_folder='my_project/static')
```

# Server launch

Once Autofront has been initialized and your routes have been created, starting the server is simple:

```python
autofront.run()
```

This will start up a simple Flask server displaying a page with all of the routes you created. See [getting started](https://github.com/JimmyLamothe/autofront/wiki/Getting-started) for information on accessing the server on your local network.

## Host and port options

Both the host and the port can be modified using keyword arguments. The defaults are ```host=0.0.0.0``` and ```port=5000``` to allow for connections on your local network. Specify ```host=None``` and ```port=None``` to make the server only accessible on the computer it's running on. You can specify other values if you know what you are doing. They will be passed on to the Flask server.