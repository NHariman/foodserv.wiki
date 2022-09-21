# Kernel Queues 

## Using Kernel Event Notification

All system calls always notify the kernel, which makes this the perfect place to get notifications from.
The idea behind `kqueue`:

*We create a kernel event queue where we show our interest for specific events, when the kernal has information about one of these events it will push it into our queue.*

### Kernel Event Process
1. Create a kernel event queue using system call `kqueue()` which returns a fildes.
2. Set up our `kqueue` to register our interest in specific events by using the `kevent()` system call.
3. We use `kevent()` again to listen for the events to be triggered.

## Monitoring Socket Events Using `kqueue`

<!-- Encapsulate the code that handle the reading from the socket.  -->
<!--  -->

1. **Creating our kqueue**:

```
_sock_queue = kqueue();
// if _sockqueue == -1 return exception
```

`_sock_queue` now holds a fildes, we can access our kernel queue by accessing this variable.

2. **Register our events**

Next we want to register our interest in a specific event, 
using the `kevent` system call. 

```
int kevent(int kq, const struct kevent *changelist, int nchanges, struct kevent *eventlist, int nevents, const struct timespec *timeout);
```

The `changelist` paramenter is a kevent structure, the system call will use the information in this structure to register our interests in the events described by changelist.

If `changelist` is null, the system call will be blocking, this is NOT allowed in webserv.

To set the `changelist` variable, we need to understand the kevent structure:

```
struct kevent {
        uintptr_t   ident;          /* identifier for this event */
        int16_t     filter;         /* filter for event */
        uint16_t    flags;          /* general flags */
        uint32_t    fflags;         /* filter-specific flags */
        intptr_t    data;           /* filter-specific data */
        void        *udata;         /* opaque user data identifier */
};
```

The structure can be filled manual, or by the kevent system call. Remember that some of the fields only make sense when written by the triggered event (so dont feel the need to fill everything).

- `ident`: this property is used to identify our event. This could be a file descriptor for a socket. In combination with the `filter` property, we can determine what `ident` points to.
- `filter`: identifies the filter to be used for this event.
    - `EVFILT_READ` triggers when fd is ready for reading.
    - `EVFILT_WRITE` triggers when fd is available for writing.
- `flags`: this property indicates the actions for this event.
    - `EV_ADD` - adds the event to the kernel queue.
    - `EV_ENABLE` - allows the kevent to return the event if the event is triggered.
- `fflags`: filter specific flags (we set this to null).
- `data`: filter specific data, kevent can write this field when event is triggered (set to null).
- `udata`: opaque user-defined value passed through keren (set to null).



## Initializing Kernel Event in Webserv

```C++
int           _kq;
struct kevent _sock_event;

// our kqueue
if ((_kq = kqueue()) == -1)
    throw KqueueException();

// our kevent struct for listening
EV_SET(&_sock_event, _listening_socket, EVFILT_READ, EV_ADD | EV_ENABLE, 0, 0, 0);

// here we register with our interest (reading)
// described by _sock_event
kevent(_kq, _soxk_event, 1, NULL, 0, NULL);
```

# NOTES
- set up a listening socket for all ports in the config file
- this makes sense, because if a request comes in and it requests a different port, it will go to the default port in the nginx file.
- you want to reacte listening events on all these sockets

<!-- https://rderik.com/blog/using-kernel-queues-kqueue-notifications-in-swift/ -->