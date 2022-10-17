# Basic Networking Knowledge 

## IP addresses and address structs

### IP internet protocol
An IP address is a numerical label assigned to each device connected to a computer network that uses the IP protocol for communication. An IP address acts as an identifier for a specific device on a particular network.

#### IPv4
IPv4 is the first version of IP deployed for production. It uses a 32-bit address shema to store 2^32 addresses. 

#### IPv6
Is the more reecnt version of the IP, deployed to add more IPs. With 128 bit address space it allows loads of new unique addresses.

#### Key differences
- IPv4 is 32-bit whereas IPv6 is 128-bit
- IPv4 is numerical whereas IPv6 is alphanumerical
- IPv4 binary bits are separated by a dot whereas IPv6 binary bits are seperated by a colon
- IPv4 offers 12 header fields whereas IPv6 offers 8 header fields
- IPv4 supports broadcast whereas IPv6 doesn’t support broadcast

```
Loopback address -- local host -- "machine i am running on now"
IPv4: 127.0.0.1
IPv6: 0000:0000:0000:0000:0000:0000:0000:0001 or ::1
```

## Port Numbers
Besides the IP address TCP also uses another address: the port number. This is a 16-bit number, like the local address for the connection. *Think of the IP address as the address of a hotel, and the port number as the room number.* A computer handles different kind of services like webservices, email services and all different services have different port numbers. HTTP has port number 80. Ports under 1024 are often considered special and reserved. 

## Byte order
*Your computer stores numbers in Host Byte Order.*

Generally the two-byte hex number `b34f` will be stored in two sequetial bytes: `b3` followed by `4f`. This number, stored with the big end first, is called **Big Endian**. Big endian is also referred to as **Network Byte Order**, because it is the order used for network programming. 

A few computers store bytes reversed, so `b34f` will be stored in memory as the sequential bytes `4f` followed by `b3`. This storage method is called **little endian**.

Getting the correct Host Byte Order, we just assume that the computer does it incorrect and you always run the value through a function to set it to Network Byte Order. 

```
htons() - host to network short (two bytes)
htonl() - host to network long (four bytes)
ntohs() - network to host short
ntohl() - network to host long
```

## Network Structs

### struct addrinfo
This structure is used to prep the socket address structures for subsequent use. 

```C++
struct addrinfo {
    int              ai_flags;     // AI_PASSIVE, AI_CANONNAME, etc.
    int              ai_family;    // AF_INET, AF_INET6, AF_UNSPEC
    int              ai_socktype;  // SOCK_STREAM, SOCK_DGRAM
    int              ai_protocol;  // use 0 for "any"
    size_t           ai_addrlen;   // size of ai_addr in bytes
    struct sockaddr *ai_addr;      // struct sockaddr_in or _in6
    char            *ai_canonname; // full canonical hostname
    struct addrinfo *ai_next;      // linked list, next node
};
```

**USAGE:** You load up this struct a bit and then call getaddrinfo(), which will return a pointer to a new linked list of these structures filled out. ai_next points to the next element, as there could be several results to choose from.

The `ai_addr` field is a pointer to another struct: `struct sockaddr`.

### struct sockaddr
Often a call to `getaddrinfo()` to fill out your `struct addrinfo` is all you need. However you will need to get inside these structs to get the values out.

```C++
struct sockaddr {
    unsigned short  sa_family;
    char            sa_data[14];
}
```

`sa_family` will be AF_INET or AF_INET6.<br>
`sa_data` contains a destination address and port number for the socket.

To deal with `struct sockaddr`, a parralel structure was created: `struct sockaddr_in` (in for internet).

*A pointer to a struct sockaddr_in can be cast to a pointer to a struct sockaddr and vice versa. As connect() wants a struct sockaddr*, you can still use struct sockaddr_in and cast it last minute.*

### struct sockaddr_in
This structure makes it easy to reference elements of the socket address.
```C++
// IPv4 version
struct sockaddr_in {
    short int           sin_family; // address family: AF_INET
    unsigned short int  sin_port; // port number
    struct in_addr      sin_addr; // internet address
	unsigned char		sin_zero[8]; // same size of struct sockaddr
};

struct in_addr {
	uint32_t	s_addr; // a 32 int bit
};
```

`sin_zero` should be set to all zeros with the `memset()` function.<br>
`sin_family` corresponts to sa_family in struct sockaddr and should be set to AF_INET.<br>
`sin_port` must be in network byte order by using `htons()`. <br>
`sin_addr.s_addr` is a struct being a 4 byte IP address in network byte order.


```C++
// IPv6 version
struct sockaddr_in6 {
	u_int16_t			sin6_family; // address family: AF_INET6
	u_int16_t			sin6_port; // port number, network byte order
	u_int16_t			sin6_flowinfo; // IPv6 flow information
	struct in6_addr		sin6_addr; // IPv6 address
	u_int32_t			sin6_scope_id; // scopre id
};

struct in6_addr {
	unsigned char	s6_addr[16]; // IPv6 address
}
```

There is a structure `struct sockaddr_storage` that is designed to hold both IPv4 and IPv6 structures. Sometimes you wont know in advance if IPv4 or IPv6 will be used. So you pass in this parallel structure, and then cast it to the type you need.

```c++
struct sockaddr_storage {
    sa_family_t  ss_family;     // address family

    // all this is padding, implementation specific, ignore it:
    char      __ss_pad1[_SS_PAD1SIZE];
    int64_t   __ss_align;
    char      __ss_pad2[_SS_PAD2SIZE];
};
```
Check the `ss_family` field to see if its AF_INET or AF_INET6. Then you can cast it to a `struct sockaddr_in` or `struct sockaddr_in6`.

## Manipulating IP addresses

### Converting a string IP address to a binary representation of the IP address
`inet_pton()` -- *pton stands for presentation to network* <br>
Say you have a `struct sockaddr_in` and an IP address `“10.12.110.57”` or `“2001:db8:63b3:1::3490”` which you want to store in it. The function you want to use is `inet_pton()`, which converts an IP address in numbers-and-dots notation eather into a `struct in_addr` or `struct in6_addr`.

The conversions can be made as follows:
```c++
struct sockaddr_in sa; // IPv4
struct sockaddr_in6 sa6; // IPv6
inet_pton(AF_INET, "10.12.110.57", &(sa.sin_addr)); // IPv4
inet_pton(AF_INET6, "2001:db8:63b3:1::3490", &(sa6.sin6_addr)); // IPv6
```

NOTE: inet_pton returns -1 on error, don't forget to check this.

### Converting the binary representation of an IP address to the string IP address
`inet_ntop()` -- *ntop stands for network to presentation*
Using `inet_ntop()` will convert the binary presentation of the IP address to the string version.

```C++
// IPv4:
char 	ip4[INET_ADDRSTRLEN];  // space to hold the IPv4 string
struct	sockaddr_in sa;      // pretend this is loaded with something
inet_ntop(AF_INET, &(sa.sin_addr), ip4, INET_ADDRSTRLEN);
printf("The IPv4 address is: %s\n", ip4);

// IPv6:
char	ip6[INET6_ADDRSTRLEN]; // space to hold the IPv6 string
struct	sockaddr_in6 sa6;    // pretend this is loaded with something
inet_ntop(AF_INET6, &(sa6.sin6_addr), ip6, INET6_ADDRSTRLEN);
printf("The address is: %s\n", ip6);
```

## getaddrinfo()
This function returns information on a particular host name (such as its IP address) and loads up `struct sockaddr` for you, taking care of the details like if its IPv4 and IPv6.

```C++
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>

int getaddrinfo(const char *nodename, const char *servname,
                const struct addrinfo *hints, struct addrinfo **res);

void freeaddrinfo(struct addrinfo *ai);

const char *gai_strerror(int ecode);

struct addrinfo {
	int     	ai_flags;		// AI_PASSIVE, AI_CANONNAME, ...
	int     	ai_family;		// AF_xxx
	int    		ai_socktype;	// SOCK_xxx
	int     	ai_protocol;	// 0 (auto) or IPPROTO_TCP, IPPROTO_UDP
	socklen_t	ai_addrlen; 	// length of ai_addr
	char		*ai_cannonname;	// canonical name for nodename

	struct sockaddr	*ai_addr;	// binary address of the IP
	struct addrinfo	*ai_next;	// next structure in a linked list
};
```

The hostname that you are interested in, goes into `nodename`. This can either be *"www.example.com"* or a IPv4/6 address passed as a string. <br>
The `servername` parameter is the port number passed as a string, "80".<br>
The `hints` is where we get to define what the getaddrinfo() function is going to do, give it the addrinfo struct.

The struct addrinfo should have ai_family set to AF_UNSPEC, socktype should be set to SOCK_STREAM and ai_protocol to 0 so its automatically chooses the correct protocol type.


> ### After calling getaddrinfo()

If everything works properly, though, servinfo will point to a linked list of struct addrinfos, each of which contains a struct sockaddr of some kind that we can use later.

The caller can process each addrinfo structure in this the by following the ai_next pointer, until a null pointer is encountered. In each returned addrinfo structure the three members ai_family , ai_socktype , and ai_protocol are the corresponding arguments for a call to the `socket()` function. In each addrinfo structure the ai_addr member points to a filled-in socket address structure whose length is specified by the ai_addrlen member.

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
