# Getting started

Basic usage is very simple:

```python
import autofront
from my_module import my_function

autofront.initialize()

autofront.create_route(my_function)

autofront.run()
```

This will start a simple Flask server at localhost:5000. You can access it from any browser. You'll find a simple web page with your function as a link.

[[https://github.com/JimmyLamothe/autofront/blob/master/wiki/Example%201%20Pre.png|alt=Example 1 Pre]]

Click on the link to run your function. 

[[https://github.com/JimmyLamothe/autofront/blob/master/wiki/Example%201%20Post.png|alt=Example 1 Post]]

Accessing the function on localhost:5000 is great for development and gives you a simple web-based graphical interface for your programs. But you can also easily access the front-end from your phone or a browser on another computer.

First, you need to find the local ip address of the computer running the autofront Flask server. This step varies from system to system. On Mac or Linux, try typing the following command in the terminal:

```
ipconfig getifaddr en0
```

For Windows 10, the following link explains the procedure:

https://support.microsoft.com/fr-ca/help/4026518/windows-10-find-your-ip-address

Enter the correct address and the port in your web browser in the following format:

```
ipaddress:port
```

For example:

```
192.168.0.172:5000
```

You can now run your functions and scripts from any browser connected to your local network.