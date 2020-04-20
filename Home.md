# Autofront

Autofront is an automatic front-end for Python developers. In theory, any function or script can be run directly from any web browser on your local network.

Basic usage is very simple:

```python
import autofront
from my_module import my_function

autofront.create_route(my_function)

autofront.run()
```

This will start a simple Flask server at localhost:5000. You can access it from any browser. You'll find a simple web page with your function as a link.



Click on the link to run your function. 