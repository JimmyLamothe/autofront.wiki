# Getting started

Basic usage is simple:

```python
import autofront
from my_module import my_function

autofront.initialize()

autofront.create_route(my_function)

autofront.run()
```
* Create a new file.
* Import Autofront and your functions.
* Initialize the server.
* Create routes to your functions.
* Start the server.

This will start a simple Flask server at 0.0.0.0:5000. Access it from any browser on the same computer. You'll find a simple web page with the name of your function and a "Go" button. Click on the button to run your function. 

This is useful for development and gives you a simple web-based graphical interface for your programs. But you can also easily access the server from your phone or another computer on the local network.

First, you need the local ip address of the computer running the autofront Flask server. This step varies from system to system. On Mac or Linux, try typing the following command in the terminal:

```
ipconfig getifaddr en0
```

Here is the procedure for [Windows 10](https://support.microsoft.com/fr-ca/help/4026518/windows-10-find-your-ip-address)

Enter the correct address and the port in your web browser in the following format:

```
ipaddress:port
```

For example:

```
192.168.0.179:5000
```

You can now run your functions and scripts from any browser connected to your local network.