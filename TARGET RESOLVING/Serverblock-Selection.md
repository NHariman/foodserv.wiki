# Server Block Selection

*How does our webserv select the correct server block based on the HTTP client request.*

Each time a client request is made, a process of determining which server block should be used to handle the request is started. 

The Host header of the request will be used to select the best matching server block.

Host synthax: `Host: <host>:<port>` , `Host: developer.mozilla.org`<br>
**EXAMPLE:** When typing `http://172.217.3.1:80` the host will be `Host: 172.217.3.100:80`.

### Server Block
A server block defines a virtual server used to handle requests of a defined type. Multiple server blocks can be defined. Based on the requested domain name and port, a disicion is made on which server block to use.

### Listen directive
The listen directive tells the server to accept incoming requests only on the specified port or address and port combinations.<br>
- If only a port number is specified, the server listens to the given port on all interfaces.
- If an IP address is also given the server will listen on the given port and interface.

The listen block can be configured to:
- A solo IP address that listens for requests on default port 80.
- A solo port that listen to any interface on that port.
- A port and IP combination.

## How Nginx decides which server block will handle the request
The best possible matching server block is selected by looking at the directives `listen` and `server_name`.

### Selection Process in Steps
1. Find possible matches within the `listen` directive.
2.  **a)** If only one serverblock matches : *tadaaa this is the one serving the request*.<br>
    **b)** If multiple possible server blocks, go on to step 3.
3. Find possible matches within the `server_name` directive.

<br>

> ### 1. Finding matches within the listen directive
First look at the port of the request and match this against the listen directive of the request, to build a list of server blocks that can possible match the request. Parsing the serverblocks will isolate the serverblocks blocks that can resolve the request.

Rules for selection possible matches: <br>
- Missing `listen directive` values get filled in by there default values. IP and port will be forced into completion with defauls in order to process requests.
    - A block containing no listen directive will be set to `0.0.0.0:80`.
    - A block missing a port but has an IP address 111.111.111.111 will be set to port 80, `111.111.111.111:80`.
    - When only the IP is missing and the port in 8080, the default IP will be set `0.0.0.0:8080`.

**EXAMPLE**: If example.com is on port 80, with an IP of 192.168.1.10, the first block in this example will always be the one that accommodates the request, regardless of what the server_name directive says.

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
When there are multiple listen directives that are equally specific, which results in multiple compatible server blocks, the server_name directive will be checked. <br>

The server_name directives of each qualified server block will be checked.
- First attemp will be identifying a server_name matching the `Host` header of the request exactly. The first exact match found will be the server block serving the request.
- If no exact match found, we will use the default server block for that port and IP address combination. In our webserv the default will be the first server block.

## Class ServerSelection
The `ServerSelection` class takes the target and the host from the http request, for example `target=80 host=localhost`. And then goes through the selection steps explained above.

The getter function `ServerContext GetChosenServerContext()` will return the selected server block.
