# Getting started

Basic usage is simple:

```python
import autofront
from my_module import my_function

autofront.create_route(my_function)

autofront.run()
```
* Create a new Python script.
* Import Autofront and your functions.
* Create routes to your functions.
* Start the server.

A Flask server will launch at 0.0.0.0:5000 (or localhost:5000). Access it from any browser on the same computer. You'll find a page with the name of your function and a "Go" button. Click it to run your function.


This is useful for development and gives you a simple web-based interface for your programs. But you can also easily access the server from your phone or another computer on the local network.

First, you need the local ip address of the computer running autofront. This step varies from system to system. On Mac, type the following command in the terminal:

```
ipconfig getifaddr en0
```

This link gives the procedure for [Windows 10](https://support.microsoft.com/fr-ca/help/4026518/windows-10-find-your-ip-address)

For Linux, the exact procedure varies, it's probably best to look it up for your system on Google. You can try finding your network adapter's inet value in the output of this command:
 
```
ip a
```

Once you have the address, enter it in your browser in the following format, adding the port (default 5000) at the end:

```
ipaddress:port
```

For example:

```
192.168.0.179:5000
```

You can now run your functions and scripts from any browser connected to your local network.

See [Creating routes](https://github.com/JimmyLamothe/autofront/wiki/Creating-routes) for more detailed information on creating routes to functions and scripts.