# Which serverblock will serve our HTML

*How does our webserv select the correct server block based on the HTTP client request.*

Each time a client request is made, a process of determining which server block should be used to handle the request is started. 

### Server Block
A server block defines a virtual server used to handle requests of a defined type. Multiple server blocks can be defined. Based on the requested domain name, port and IP address, a disicion is made on which server block to use.

### Location Block
A location block lives within a server block. It is used to define how requests are handled for different resources and URIs.

### Listen directive
The listen directive tells the server to accept incoming requests only on the specified port or address and port combinations.<br>
- If only a port number is specified, the server listens to the given port on all interfaces.
- If an IP address is also given the server will listen on the given port and interface.

The listen block can be configured to:
- A solo IP address that listens for requests on default port 80.
- A solo port that listen to any interface on that port.
- A port and IP combination.

<!-- TODO: localhost:80 -> accept this and change is to address 127.0.0.1 -->

<!-- NOTE: need clarification on where it receives the IP. The port is always given, the IP can be given in server_name, but can an IP and a server_name be given, and is so how is this received. -->

## How Nginx decides which server block will handle the request
*The procedure for detemining which server blocks will be used to satisfy a request.*

The best possible match is selected by looking at directives `listen` and `server_name`.

### Process in steps
1. Find possible matches within the `listen` directive.
2.  **a)** If only one serverblock matches : *tadaaa this is the one serving the request*.<br>
    **b)** If multiple possible server blocks, go on to step 3.
3. Find possible matches within the `server_name` directive.

<br>

> ### 1. Finding matches within the listen directive
First look at the IP address and the port of the request. It matches this against the listen directive of the request to build a list of server blocks that can possible match the request. Parsing the serverblocks will isoloate the serverblocks blocks that can resolve the request.

Rules for selection possible matches: <br>
- Missing `listen directive` values get filled in by there default values. IP and port will be forced into completion with defauls in order to process requests.
    - A block containing no listen directive will be set to `0.0.0.0:80`.
    - A block missing a port but has an IP address 111.111.111.111 will be set to port 80, `111.111.111.111:80`.
    - When only the IP is missing and the port in 8080, the default IP will be set `0.0.0.0:8080`.

EXAMPLE: If example.com is on port 80, with an IP of 192.168.1.10, the first block in this example will always be the one that accommodates the request, regardless of what the server_name directive says.

```
server {
    listen 192.168.1.10;
    ...
}

server {
    listen 80;
    server_name example.com;
}
```

<br>

> ### 2. Finding matches within the server_name directive
When there are multiple listen directives that are equally specific, the request 'Host header' will be checked. <br>
Host synthax: `Host: <host>:<port>` , `Host: developer.mozilla.org`<br>
When typing `http://172.217.3.1` the host will be `Host: 172.217.3.100`.

The server_name directives of each qualified server_block will be checked.
- First attemp will be identifying a server_name mathcing the `Host` header of the request exactly. The first exact match found will be the server block serving the request.
<!-- BACKLOG: nginx checks use of wildcard * -->
- If no exact match found, we will use the default server block for that port and IP address combination.
<!-- what do we use as default?
    option 1: the first server_block in the config file
    option 2: the first compatible server_block after selecting throught the listen directive -->



### NOTE:
Server Selection will never throw an exception. The NginxConfig class already checks if the config file is valid.<br>
In the case that no good match is found the first server block will be chosen.<br>
Conclusion: ServerSelection class will always return a server block.