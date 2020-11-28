# Getting started

Basic usage is simple:

```python
import autofront
from my_module import my_function

autofront.create_route(my_function)

autofront.run()
```
* Create a new Python script.
* Import autofront and your functions.
* Create routes to your functions.
* Start the server.

A Flask server will launch at ```0.0.0.0:5000``` (or ```localhost:5000```). Access it from any browser on the same computer. You'll find a page with the name of your function and a "Go" button. Click it to run your function.

This is useful for development and gives you a simple web interface for your programs. But you can also easily access the server from your phone or another computer on the local network. When you start the server, autofront prints your local IP address to the console. Simply type the address in your browser (for example: ```192.168.0.179:5000```). Local IP addresses rarely change on your local network, so you can bookmark it for future use. If it does change, simply look it up in the console the next time you start your server.

If autofront fails to detect your local IP, you can easily google the correct method to find it on your operating system. Just google ```get local ip address [name_of_your_os]```.

You can now run your functions and scripts from any browser connected to your local network.

You can speed up most functions by setting the ```join``` keyword argument, as [explained here](https://github.com/JimmyLamothe/autofront/wiki/Creating-routes#functions-and-scripts-without-input-calls).

See [Creating routes](https://github.com/JimmyLamothe/autofront/wiki/Creating-routes) for more detailed information on creating routes to functions and scripts.