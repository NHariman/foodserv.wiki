# Kernel Event Queue
> kqueue, kevent, EV_SET

*Kernel event queue is a fast signal-delivery mechanism which allows server software to process events from OS.*

The main purpose of kernel event queue is to deliver notifications from network sockets.

> Our webserv needs to be notified when any of its sockets is ready to read or write data, OS kernel serves this purpose by maintaining a list of all registered and signalled events.

## KQ API Principles
1. **Create kernal event queue:** Calling a function which returns the descriptor of our new KQ. We can create as many KQ objects as we want, but there is no point creating more than 1 per process/thread.
2. **Attach fildes:** We have to tell kernal event queue that we want it to notify us about particular discriptors through a particular kernel even queue object. Here we also associate some data with the discriptor, usually with a pointer to some kind of structure object. The attaching is only needed once for each descriptor, this is usually done after the discriptor is configured and ready for I/O operations.
3. **Wait for incoming events from kernel event queue:** When the server has nothing to do, it calls a KQ waiting function. We specify the output array of events and timeout value as parameters when calling this function. It fills our array with information about which events signalled and how they signaled. Using an array of events saves CPU time. By using timeout value we control how much time this KQ function can block internally. If we specify a positive value, the function will block for this about of time, if we specify 0, it won't block at all and return immediately.
4. **Destroy kernel event queue object:**

```C++
#include <sys/types.h>
#include <sys/event.h>

int     kqueue(void);
int     kevent(int kq, const struct kevent *changelist, int nchanges, struct kevent *eventlist, int nevents, const struct timespec *timeout);
EV_SET(&kev, ident, filter, flags, fflags, data, udata);
```

`kqueue()` provides a method of notifying the user when an event happes based on the results of small pieces of kernel code termed filters. A kevent is identified by the `<ident, filter>` pair, there may only be one kevent per kqueue.

