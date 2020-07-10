# Server initialization

You can change server options by initializing autofront before creating your routes. This initializes the server with default options:

```python
autofront.initialize()
```
Without any kwargs, this doesn't change anything as create_route automatically initializes the server with default options if it hasn't been done manually.

## Top display

By default, autofront displays print calls and return values after all route commands. You can change this so the display is at the top of your page:

```python
autofront.initialize(top=True)
```

## Print exceptions

By default, Autofront tries to display your routes' runtime exceptions in the browser. If you prefer exceptions to be displayed in the console, use the print_exceptions kwarg:

```python
autofront.initialize(print_exceptions=False)
```

## Custom templates

Users knowlegeable in HTML can customize Autofront's basic template. Download ```functions.html``` from the Github repository and edit it to fit your needs. Consult Flask's [template documentation](https://flask.palletsprojects.com/en/1.1.x/tutorial/templates/) for more information. Custom templates must be named ```functions.html``` and should be placed in a ```templates``` directory inside your main project directory.

To activate a custom template, use the template_folder kwarg:

```python
autofront.initialize(template_folder='path/to/my/template')
```

Only initialize autofront once. If you need to modify more than one keyword argument, do so in the same function call.

```python
autofront.initialize(template_folder='path/to/my/template', static_folder='path/to/my/static')
```

# Server launch

Once Autofront has been initialized and your routes have been created, starting the server is simple:

```python
autofront.run()
```

This will start up a simple Flask server displaying a page with all of the routes you created. See [getting started](https://github.com/JimmyLamothe/autofront/wiki/Getting-started) for information on accessing the server on your local network.

## Host and port options

Both the host and the port can be modified using keyword arguments. The defaults are ```host=0.0.0.0``` and ```port=5000``` to allow for connections on your local network. Specify ```host=None``` and ```port=None``` to make the server only accessible on the computer it's running on. You can specify other values if you know what you are doing. They will be passed on to the Flask server.