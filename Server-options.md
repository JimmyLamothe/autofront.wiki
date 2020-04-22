# Server initialization

Initialize autofront before creating your routes:

```python
autofront.initialize()
```
## Browser exceptions

By default, Autofront displays your routes' runtime exceptions in the browser instead of raising them. This behavior can be changed with the raise_exceptions keyword argument.

```python
autofront.initialize(raise_exceptions=True)
```
Note: Autofront only tries to catch the exceptions thrown by the function call in your route. Any exceptions encountered by Autofront before or after running your functions (for example, when interpreting live arguments) will be raised normally and lead to an error page.

## Custom templates

Users knowlegeable in HTML can customize Autofront's basic template. Download ```functions.html``` from the Github repository and edit it to fit your needs. Consult Flask's [template documentation](https://flask.palletsprojects.com/en/1.1.x/tutorial/templates/) for more information. Custom templates must be named ```functions.html``` and may be placed in any directory. Typically this would be a ```templates``` directory inside your main project directory.

To activate a custom template, simply specify the directory path when initializing Autofront.

```python
autofront.initialize(template_folder=your_directory_path)
```

Only initialize autofront once. If you need to modify both keyword arguments, do so in the same function call.

```python
autofront.initialize(raise_exceptions=True, template_folder=your_directory_path)
```

# Server launch

Once Autofront has been initialized and your routes have been created, starting the server is simple:

```python
autofront.run()
```

This will start up a simple Flask server displaying a page with all of the routes you created. See [getting started](https://github.com/JimmyLamothe/autofront/wiki/Getting-started) for information on accessing the server on your local network.

Both the host and the port can be modified using keyword arguments. The defaults are ```host=0.0.0.0``` and ```port=5000``` to allow for connections on your local network. Specify ```host=None``` and ```port=None``` to make the server only accessible on the computer it's running on. You can specify other values if you know what you are doing. They will be passed on to the Flask server.