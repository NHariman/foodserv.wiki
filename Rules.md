# Project Requirements and Coding Style
<!-- stating the requirements of the projects -->

## Project Requirements
* The program must take a [configuration file](Config-file.md) as argument, or use a default path.
* The server must never block and the client can be bounced properly if neccessary.
* It must be non-blocking and use 1 poll() (or equavalent) for all the I/O ooperation between client and server. This includes listen.
* poll() (or equivalent) must check read and write at the same time.
* Never do a read or write operation without going through poll() (or equavalent).
* poll() is not needed before reading your configuration file.
* Checking errno value after a read or write operation is forbidden.
* You can use every macro and define like FD_SET, FD_CLR, FD_ISSET, FD_ZERO.
* A request to your server should never hang forever.
* Your server must be compatible with the web browser of your choice.
* We will consider that NGINX is HTTP 1.1 compliant and may be used to compare headers and answer behaviors.
* Your HTTP response status codes must be accurate.
* You server must have default error pages if none are provided.
* You can’t use fork for something else than CGI (like PHP, or Python, and so forth).
* You must be able to serve a fully static website.
* Clients must be able to upload files.
* You need at least GET, POST and DELETE methods.
* Your server must be able to listen to multiple ports (see Configuration file).
* You are allowed yo use fcntl() only as follows: fcntl(fd, F_SETFL, O_NONBLOCK);

## Configuration file requirements
In the configuration file you should be able to:
* Choose the port and host of each server.
* Setup the server_names or not.
* The first server for a host:port will be the default for this host:port, it will answer to all the requests that don't belong to an other server.
* Set up default pages
* Limit client body size
* Setup routes with one or multiple of the following rules (regex NOT included):
    * Define a list of accepted HTTP methods for the route.
    * Define a HTTP redirection.
    * Define a directory or a file from where the file should be reached.
    * Turn on or off directory listing.
    * Set a default file to answer if the request is a directory.
    * Execute CGI based on certain file extensions (.php)
    * Make a route able to accept uploaded files and configure where they should be saved.

Some configuration files must be provides and default basic files to test and demonstrate every feature works.

Compare the behavior of the configuration file with Nginx's. 

<!-- Also explain what style we enforce? -->
<!-- Google testing framework? -->

## Coding Style
Because it is a group project we decided to enforce the same coding styles to keep the code clean. 

> Type names (classes, structs)
* Pascal case: every word is capatilized, no underscore: `RequestParserClass`

> Method (function) names
* Pascal case: `RequestParser::ParseRequestLine()`

> Attribute (variable) / method parameter names
* Snake case: all lowercase with underscores between words
* e.g. `char public_attr`
* e.g. `void MyFunction(std::string function_arg)`
* Private attributes: start with underscore
* e.g. `int _private_attr`

> File names
* Snake case: `request_parser.cpp`