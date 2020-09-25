## Product Definition
The proxy will constantly wait for requests and responses from the client and the different servers and will analyze the messages (packets) passed. It will check with every message if it wants to be banned or edited; and will try and block/edit the message. If a message is wanted to be edited by the admin, the proxy will try to decode it and find if it is editable. If it is, it will try to edit it. If an error is raised then the packet will remain un-edited, and the proxy will alert the admin that the message could not be edited. 
## Project Constraints and Requirements
The goal is to provide the user with a feeling that there is no proxy in the middle, and to let the messages flow between the user and the various domains. 

The proxy cannot modify HTTPS connection due to its encrypted traffic nature. 

The product cannot edit and manipulate encrypted messages (HTTPS) and will not attempt to do so. It cannot edit images, files, videos, etc. Only text/html messages. 

 

The product can get slow and even not work properly if it encounters a message that needs and can be edited, but is too long. The reason for that is the product needs to parse every line and character before editing to minimalize formatting braking, and the longer the message, the longer the process will take; hence more resources and time will be lost; resulting in the problems stated above. 

The product can also cause "broken pages" due to the unsupported words and amount of words in a page. Formatting errors could cause the page to just show up or to show up not formatted correctly. 

 

The encoding and charset of the pages is known to be located at the "Content-Type" section after the semicolon. For example: "Content-Type: html/text; utf-8". The proxy will try to decode the message if it sees that in the "Content-Type" there is "text/html". In some cases the charset specified is not utf-8, and the proxy will encounter a decoding error resulting termination of editing and sending raw un-edited data. Adding more decoding options will require external plug-ins. 

 

Other than that, it is required to have internet access in order for the proxy to work properly. 

It will, however, be able to handle connection errors, empty messages, ban sites and so on regardless of its encryption. 

Finally, the proxy supports multiple computers connecting to it. 
## Main Algorithms
The product is the connector and reporter between the user and the web. It forwards the packets received and sent, while checking blocked sites and forbidden content, modifies them if needed, and reports to the admin user, who as the ability to change and configure the proxy’s behavior. 

1. As for now, there are two main algorithms: 

    * The open-connection algorithm: The user asks for a certain HTTP site, for instance. He sends a request through Proxy server, which forwards it to the destination. After that the response gets to the proxy and when the entire message was received the proxy forwards it to the client. If the message is deemed to be blacklisted, then the proxy does not forward it. If the message needs to be edited then the proxy tries to see if it can edit it, and if it can it does so before forwarding it.    
The problem with this algorithm is that when a server that has the website receives the request, it opens a tunnel and sends the contents of the page usually by chunks. If a message is not completed within the tunnel, the proxy tries to wait for a signal that marks the end of the contents of the page. it will wait for that signal, and in result will take more resources and time that can be used to receive, edit and control other messages. 

    * The encrypted-connection algorithm: The user asks for a certain HTTPS site through the Proxy. The Proxy server reads the request and forwards the packet to the address specified by the sender; which is the user in this case. The HTTPS site responds back, and the Proxy server starts to forward messages between the two (The HTTPS site and the user). 

2. The main potential challenge refers to the product's requirement to handle broken connections– the product therefore has a control system where it checks whether the connection is still alive, and if not, it breaks the connection too (instead of trying to re-connect).    
In case of an error of any kind, the Proxy server tries to overcome it in multiple ways; such as trying to forward a message again if there is no response. If the problem is not solved, the Proxy tries to keep running and ignores it. If the amount of problems is too big, the proxy sends the user an error message (such as ‘404 Not Found’) and restarts. 

3. Another challenge is the need to edit sites that the admin user chose to modify due to banned content. The challenge is to successfully edit an HTTP response packet so that the transition will not fail, and to do it, the proxy checks if the message is editable and not encoded in different encoding types. 

4. The product can “change” the bandwidth of a user by waiting between forward actions, and will monitor messages that pass by saving all of them, and displaying the wanted data (like how many times a certain domain was reached)
## User Interface
The proxy consists of 4 windows intertwined by one container window that switches between the four. 

The main window:  
![](https://sway.office.com/s/DwpsHJPd4BVeJ0EW/images/sNyBnZLggUIkXo?quality=1280)  
From this window the admin can access the configuration window and save the changes he made. 

The details/log window:  
![](https://sway.office.com/s/DwpsHJPd4BVeJ0EW/images/ZvYTXNNia3ayhG?quality=800)  
This window displays everything that the program logs. The admin can access the configuration window to change and save settings that he wants. 

The configuration window:  
![](https://sway.office.com/s/DwpsHJPd4BVeJ0EW/images/dbAG8tHWIbGDl0?quality=800)  
From this window the admin can access the advanced configuration window. This window can be used to configure the blacklist and the desired port to be blocked. 

The advanced configuration window:  
![](https://sway.office.com/s/DwpsHJPd4BVeJ0EW/images/5S7PFRnpU3U362?quality=800)  
In this window the admin can add sites that he wants to be edited.
## Use Cases
I chose to describe the product with a simple flowchart due to the simple way it can describe how the proxy works.  
![](https://sway.office.com/s/DwpsHJPd4BVeJ0EW/images/4Wi_Ae2y0xK7Zp?quality=320)