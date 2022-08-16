# Setting up webserv

## Socket()
*A way of connecting two nodes on a network to communicate to eachother. One socket (node) listens on a particular port or IP, while another socket (node_ reaches out to the other to form a connection. Server forms the listener socket, while the client reaches out to the server.*

```C++
#include <sys/types.h>
#include <sys/socket.h>

int socket(int domain, int type, int protocol);
```

Creating your desired socket by setting domain, type and protocol.<br>
`Domain` specifies the communication nomain. AF_INET is used IPv4, AF_INET6 for IPv6.<br>
`Type` is the communication type, we use `SOCK_STREAM` which is TCP.<br>
`Protocol` is the protocol value for IP, set to zero will use default for chosen type.

**Returns 0 on succes, -1 on error with errno set.**
<br><br>
> After creating `sockfd` we want to perform an operation on this open file descriptor. We want to set the file sttatus falgs to non blocking.

```C++
fcntl(sockfd, F_SETFL, O_NONBLOCK);
```
<br>

## Bind()
*Once you have a socket file descriptor, you can bind it with a port on your local machine.*

```C++
#include <sys/socket.h>

int bind(int sockfd, constr struct sockaddr *addr, socklen_t addrlen);
```

When a socket() is created, it exists in name space but has no address assigned to it. Bind() assigns the address specified by `addr` to the socket referred to by `sockfd`. <br>
`addrlen` specifies the size in bytes of the address structure pointed to by `addr`.<br>
It might be necesarry to assign an address using bind() before a SOCK_STREAM socket may receive connections.

**Returns positive integer on succes, -1 on error with errno set.**

> Address already in use error ...

Sometimes when rerunning a server bind() can fail claiming *"address alreadu in use"*. This means a bit of a socket that was connected is still hanging around in the kernel. You can either wait for a minute for it to clear, or add code to your program allowing to reuse the port:

```C++
int yes = 1;
if (setsockopt(sockfd, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof(yes)) == -1) {
    perror("setsockopt");
    exit (EXIT_FAILURE);
}
```

## Listen()
*When you want to wait for incoming connections and handle them in some way.*

```C++
int listen(int sockfd, int backlog);
```

`sockfd` is the socket fd from the socket() call and backlog is the number of connections allowed on the incoming queue. Incoming connections are going to wait in this queue untill you acept() them. 

> We do not want to block any incomming connections, so we set backlog to SOMAXCONN.

**listen will return -1 on error with errno set.**

## Accept()
*Someone (a client) is trying to connect() to your machine on a port which you are listening on. Their connection will be queued up waiting to be accept()ed. You call accept() and tell it to get the pending connection. It will return a brand new socket fd used for this single connection: accept_fd, the sockfd will still be listening for new incoming connections. The accept_fd is for send()ing and recv()ing.*

```C++
#include <sys/types.h>
#include <sys/socket.h>

int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
```

`sockfd` is the listening socket descriptor.<br>
`addr` is a pointer to a local struct sockaddr_storage, where the information about the incoming connection will go. <br>

**Returns -1 on error and errno is set**

## send() and recv()
*Functions for communicating over STREAM_SOCK.*
```C++
int send(int accept_fd, const void *msg, int len, int flags);
```

`acceptfd` is the fd you want to send data over, this will be the one returned to by the accept call. <br>
`msg` is a pointer to the data you want to send.<br>
`len` is the length of that data in bytes.<br>

**Returns the number of bytes actually sent out. NOTE: this might be less than the number you told it to send. Check if number of bytes returned is the same as len(msg). -1 returned on error with errno set.**

```C++
int recv(int sockfd, void *buf, int len, int flags);
```