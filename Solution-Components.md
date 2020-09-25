## Project Demarcation 
The project is comprised of the following themes: 

1. Packet Sniffing – the proxy is constantly waiting for messages to arrive. 

2. Message Changer – the proxy is constantly checking if messages can and should be edited. 

3. Message Parser – the proxy is constantly trying to parse the messages it receives and checks if they correspond to HTTP html standards. 

4. Databases – the proxy is working with 2 databases that configure its settings and setting regarding the editing and blocking of sites. 

5. Window System – the proxy application revolves around its window that communicates with and connects the whole project.
## Work Environment 
Operating systems - Windows 7, Windows 10 and Mac OS X (Yosemite and El Captain) 

### Programming language
Python 3.x language with no outside libraries. Involves the Socket and Asyncio module that enables the use of data transfer between hosts. Also has the Logging Module that lets the user safely debug and look for errors in the product. 

* databases – All databases are *.csv files that the program reads from. 

* graphics – All windows are built with the native Python 3 module “tkinter”. 

* communication – the proxy uses “Asyncio” module for communicating between the client and the host. 

### Development environment
PyCharm by JetBrain
## Topological Perspective 
![](https://eus-www.sway-cdn.com/s/DwpsHJPd4BVeJ0EW/images/Hna7sb8ukATemM?quality=550&allowAnimation=true)
## Modular Perspective
The whole project consists of 3 modules which are all connected and form the proxy itself: 

**proxy**.py – The server module. It listens to messages and checks if certain packets need to be banned or edited. It forwards the messages and closes the connections when needed. 

**changer**.py – The HTTP response message-editor module. **proxy**.py communicates with this module and provides the Changer class with the message. Then the Changer object parses the message and tries to see if it is editable. If it is, it starts editing the message and at the end returns a new message. 

**window**.py – The main module which connects the **proxy**.py module. From this window the graphical interface is loaded, and the configuration too can be accessed from here as with the details window
## Main Modules 

| _**File**_ | _Function Name_ | _Description_ |
| --- | --- | --- |
| _proxy.py_ | **main** | Creates the loop that implements the proxy and checks for updates, changes, activity, etc. |
| --- | **start\_warp\_server** | Binds server and returns the server object |
| --- | **check\_for\_updates** | Checks if there are edits in the configuration files and updates the relevant parts |
| --- | **accept\_client** | Opens and closes connection with a server |
| --- | **process\_warp** | Accepts payload form servers and forwards the packets to the user after the ban and edit checks. |
| --- | **ban\_check** | Checks if a site should be banned |
| --- | **edit\_check** | Checks if a site should be edited |
| _window.py_ | **class ProxyThread** | The thread class that starts up the proxy.py file |
| --- | **class ProxyApplication** | The main class that acts as a container for all the windows |
| --- | **class MainWin** | The main window class from which the admin can start the proxy and access the settings window |
| --- | **class DetailsWin** | The details window class that the logging happens at |
| --- | **class ConfigurationWin** | The configuration window class in which the admin user can configure site banning and |
| --- | **class SiteConfigurationWin** | The special site configuration window class in which the admin user can configure if a certain site wants to be edited and how |
| --- | **class LoggingHandler** | The logging handler class which handles the logging of the whole proxy altogether |
| _changer.py_ | **class Changer** | The changer class which receives unedited HTTP messages and tries to edit them if necessary |
| --- | **class HtmlParser** | The parser class which receives HTML code and parses it; trying to edit where it can with the information provided by the Changer class |
