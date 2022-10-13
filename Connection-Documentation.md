# Connection class
- Class representing each client and its associated file descriptor, Request, and Response (through ResponseHandler). 

### Public methods
`Connection(int fd, NginxConfig* config)`
- Socket fd/config constructor.
- **Takes**: file descriptor referring to client's socket and a pointer to an NginxConfig object.

`void Receive(char const* buffer)`
- Passes received bytes to `Request` to parse. If error, Expect, or completed request is detected, calls on `ResponseHandler` to execute the request. 
- Also resets the last activity timer when function is triggered by a read event.
- **Takes**: a char array containing the request received from the client.

`void Dispatch()`
- If response is ready to be sent, calls on `ResponseHandler::Send` to send the response to the client socket.
- If the response has been completely transmitted, sets its internal `_close_connection` boolean to true, to be checked in the kernel event loop.
- Also resets the last activity timer when function is triggered by a write event.

`bool CanClose() const`
- **Returns**: true if response has been completely transmitted and connection can be closed.

`bool HasTimedOut(double timeout = TIMEOUT_SEC) const`
- Optional parameter of `timeout` defaults to `TIMEOUT_SEC` macro defined in `utils.hpp` as 60 seconds.
- **Returns**: true if the connection has not been completed within `timeout` seconds. 