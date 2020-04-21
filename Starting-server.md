Once your routes have been created, starting the server is simple:

```python
autofront.run()
```

This will start up a simple Flask server displaying a page with all of the routes you created. See [getting started](https://github.com/JimmyLamothe/autofront/wiki/Getting-started) for information on accessing the server on your local network.

By default, Autofront displays your routes' runtime exceptions in the browser instead of raising them. This behavior can be changed with the raise_exceptions keyword argument.

```python
autofront.run(raise_exceptions=True)
```
