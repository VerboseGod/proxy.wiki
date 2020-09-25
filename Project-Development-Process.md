## Project Development Process 
The development of the project started with the following “plan”: First to create a server that just receives messages and forwards them, and after that everything else. 

After implementing the basic server, I needed to know how I to look at HTTP messages and edit them if needed. This was hard at first, and after many back and fourths between version-controls I came up with a way of parsing the message good and efficiently. 

Finally, I wrote a new module that the sole purpose of its existence was to receive un-touched HTTP response messages and to parse them and know if they are suitable for editing (If the message is an image or a gif it means that the message is not suitable for editing). 

By this time the blacklist worked fine; the basic server could single-out the server’s address and if it matches a blacklisted site then it would skip the forwarding of the message. 

The next step was to make the proxy interject sites. That was a big deal at the beginning; since the editing would cause page-breaking. After a month of working on it, it worked without any problems. 

At this point I started working on the graphical user interface, and at the same time I needed to add logging to the interface too. After implementing it, I discovered holes in the program, and proceeded working on fixing them for a whole month. 

Finally, after working for 8 months, my project was ready for demonstration and use. The only thing that I didn’t add to the project which I regret is cache; which serves as a fast way to load sites.
## Challenges and Solution
While working on the project, there were two main difficulties: 

1. The identification of messages that are encrypted/encoded as un-editable was challenging, because a message could be not encrypted using HTTPS, and still be encoded strangely, like in pictures. So, decrypting, and trying to manipulate them or simply to just encrypt back, could mess up the message and corrupt it (UTF-8 encoding can encounter characters which it cannot decrypt, and will lose them if decrypted, so if encrypted again, the characters will be lost)    
I overcame the problem by searching at the beginning of the message what kind of message it is. Only if it is “text/html” the proxy proceeds to decode it from binary. If it fails, and a Unicode Errors occurs, it cancellers the decoding and remains the message binary. 

2. The assuredness that a message could be edited was the hardest to apply, since messages could look okay (utf-8 encoded, a typical text/html message) and still, if edited, would look not good and the format would break. 
I overcame the issue by parsing the message through HTML parser, so the format won’t be damaged. The parsed message would be edited where it should be. Also, if a message encounters a decryption error, it terminates the editing process, because a text/html message should not have an un-supported character. 