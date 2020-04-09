# Hypothesis
## Theory

By the dictionary term:

> A proxy is an authority to represent someone else.

In the networking world, it has a similar meaning. A proxy or a proxy-server is basically another computer which serves as a hub through which internet requests are processed. By connecting through one of these servers, your computer sends your requests to the proxy server which then processes your request and returns what you were wanting. In this way it serves as an intermediary between your home machine and the rest of the computers on the internet. Proxies are used for number of reasons such as to filter web content, to go around restrictions such as parental blocks, to screen downloads and uploads and to provide anonymity when surfing the internet.

There are two types of proxies: forward proxy (also called "tunnel" and "gateway") and reverse proxy (used to control and protect access to a server for load-balancing, authentication, and decryption or caching).

A forward proxy, or just "proxy" provides proxy services to a client or a group of clients. There are likely hundreds of thousands of open forward proxies on the Internet. They store and forward Internet services (like the DNS, or web pages) to reduce and control the bandwidth used by the group.

A reverse proxy does the opposite of what a forward proxy does: while a forward proxy acts in behalf of clients (or requesting hosts), a reverse proxy acts in behalf of __servers__. Forward proxies can hide the identities of clients whereas reverse proxies can hide the identities of __servers__. I implemented a forward proxy, since my aim was to forward messages of the client and modify if needed the responses from the hosts.

HTTP tunneling is the process in which communications are encapsulated by using HTTP protocol. It is used to create a network link between two computers in conditions of restricted network connectivity including firewalls, NATs and ACLs, and other restrictions. Tunneling is when instead of sending a packet directly through the network, the data is sent inside another encrypted connection. Tunneling can be achieved by nearly all protocols. A tunnel is used to ship a foreign protocol across a network that normally wouldn't support it. You can take protocol A and wrap it or put it in a tunnel with protocol B.

So why do you need HTTP tunneling? Certain networks may have restricted connectivity in the form of blocked TCP/IP ports. If a user has no authorization to open any TCP connections, then HTTP tunneling might be a solution. the protocol is encapsulated inside HTTP requests that can pass through the firewall or HTTP proxy. In HTTP tunneling, HTTP protocol acts as a "wrapper" for a channel that the network protocol being tunneled uses to communicate. HTTP tunnel software is used for this purpose which consists of client-server HTTP tunneling applications that integrate with existing application software and allow them to communicate in restricted network connectivity, and that way allows the user to access blocked sites, or to share confidential resource over HTTP securely.

The most common form of HTTP tunneling is the standardized HTTP CONNECT method. the client asks an HTTP proxy server to forward the TCP connection to the desired destination. After that the server makes the connection. Once the connection has been established by the server, the proxy server continues to proxy the TCP stream to and from the client. This is how a client behind an HTTP proxy can access websites using SSL (i.e. HTTPS, port 443). Note, however, that:

- not all proxy servers support the CONNECT method or limit it to port 443 only, and
- that only the initial connection request is HTTP - after that, the server simply proxies the established TCP connection.

A HTTP tunnel can also be implemented using only the usual HTTP methods as POST, GET, PUT and DELETE.

If the client and server are trying to implement an encrypted tunnel using "CONNECT", the proxy just receives all the packets related to the tunnel and forwards them. If the tunnel is implemented without "CONNECT", and tries to send the page contents, for example, to the client using another implementation, the proxy detects it, waits for the entire page to be sent; either by one single message or by multiple ones, and then adds them up and forwards them.

![fdasf](https://upload.wikimedia.org/wikipedia/commons/b/bb/Proxy_concept_en.svg)

## Similar Products

There are a few products that let users use a proxy, such as: [Hidester](https://hidester.com/proxy/) ([https://hidester.com/proxy/](https://hidester.com/proxy/)), [hide.me](https://hide.me/proxy) ([https://hide.me/proxy](https://hide.me/proxy)), [VPNBook](https://www.vpnbook.com/webproxy) ([https://www.vpnbook.com/webproxy](https://www.vpnbook.com/webproxy)) and more.

The main difference between these products and this one is that this project has an Admin user that can see traffic summaries, manipulate user&#39;s allowed content and admin tools whilst other Proxies have no "separate Admin user" feature.

The closest product to this one is "Charles Proxy". While this product is shining with different options and cool visuals, the product in this project focuses on logging part of the communication, which lacks the options and variety of things in this project.
