# HTTPMessage class
- Super class inherited by `Request` and `Response` classes.

### Member types
| Type      |  Definition  |
| --------- | ------------ |
| FieldsMap | std::map<std::string, std::string, [case_insensitive_less](https://github.com/NHariman/foodserv/blob/main/src/utils/case_insensitive_less.hpp)> |


### Public methods
`HTTPMessage()`
- Default constructor

`HTTPMessage& operator=(HTTPMessage const& other)`
- Assignment operator
- Copies values of `other` HTTPMessage object into this one.

`virtual std::string const& GetHTTPVersion() const`
- **Returns**: parsed HTTP version as a string, e.g. "HTTP/1.1".

`virtual std::string const& GetMessageBody() const`
- **Returns**: payload body.

`virtual std::string GetField(std::string field_name) const`
- **Takes**: name of header field (**case-insensitive**).
- **Returns**: header field value associated with that name.
- OR returns macro `NO_VAL` if no such header field found. Macro is defined as "NO SUCH HEADER FIELD" in `http_message.hpp`.
- Use: `string host_val = request.GetField("host")`

`virtual FieldsMap const& GetFields() const`
- **Returns**: const-reference to private map<std::string,std::string> attribute.
- `FieldsMap` contains a map of header fields and their values.

`virtual int GetStatusCode() const`
- **Returns**: status code.

`virtual size_t	GetContentLength() const`
- **Returns**: length of the payload body.

`virtual void SetHTTPVersion(std::string const& version)`
- **Takes**: HTTP version as a string.

`virtual void SetStatusCode(int code)`
- **Takes**: status code as an int.

`virtual void SetMessageBody(std::string const& message)`
- **Takes**: payload body as a string.

`virtual void SetHeaderField(std::string field_name, std::string field_val)`
- Either inserts a new header field into the header fields map or appends `field_val` to the value of an existing field (separated by commas).
- **Takes**: name and value of header field to be inserted.

`virtual void SetContentLength(size_t content_length)`
- **Takes**: new content length as a size_t.

`virtual void RemoveField(std::string const& field_name)`
- **Takes**: name of field to be removed from the header fields map.

### Protected attributes
```c++
std::string http_version;
int status_code; // error or special codes
std::string message_body; // contents of payload
typename FieldsMap header_fields;
size_t content_length; // bytes of payload
```


# Request class
- Takes request message and parses it into its components (request method, request target, HTTP version, header fields, message body). Keeps track of bytes read.
- Inherits from HTTPMessage superclass.

### Public methods
`Request(NginxConfig* config)`
- Config file constructor
- **Takes**: a pointer to the config file.

`size_t Parse(char const* buffer)`
- Parses request once entire request header or start of message has been received. Otherwise buffers the input.
- **Takes**: request string (given as a C-string).
- **Returns**: number of bytes read.

`TargetConfig const& GetTargetConfig() const`
- **Returns**: const-reference to private TargetConfig variable.
- `TargetConfig` object contains config values for the specific request target.

`std::string const& GetMethod() const`
- **Returns**: parsed request method.

`std::string const& GetTargetString() const`
- **Returns**: parsed request target URI as a single string (after percent-decoding if applicable).
- Calls on `URI::Get()`.

`URI const& GetTargetURI() const`
- **Returns**: const-reference to private URI variable.
- `URI` object contains the request target host, path, and query.

`Request::Status GetRequestStatus() const`
- **Returns**: current status of request (Bad, Complete, Incomplete, or Expect).

`std::string GetQuery()`
- **Returns**: any queries found in the request target URI (if method is GET) or request payload (if POST).

`void SetMethod(std::string const& method)`
- Sets private request `_method` variable to `method`.
- **Takes**: method string.

`void SetTarget(std::string const& target)`
- Sets request target `URI` object to `target`.
- **Takes**: host string.
- Calls on `RequestTargetParser` through `URI::Operator=()`.

`void SetRequestStatus(Request::Status status)`
- Sets private `_request_status` variable to `status`.
- **Takes**: new status value.

`void SetTargetHost(std::string const& host)`
- Sets request target `URI` object member `_host` to `host`.
- **Takes**: host string.
- Calls on `URI::SetHost(string)` which parses input and checks if it's a valid host string.


# URI class
- Use: parse URI string into its individual components (host, port, path, query).

### Public methods
`URI(std::string const& uri_string)`
- String constructor
- **Takes**: origin-form URI string and parses it.
- Calls on internal `ParseInput` method which determines if the string is a host or path URI and calls the appropriate parser (`URIHostParser` or `RequestTargetParser`).

`URI(URI const& other)`
- Copy constructor

`URI& operator=(std::string const& uri_string)`
- Overloaded assignment operator; alternative to string constructor.
- **Takes**: origin-form URI string, clears any currently-filled components, and parses the new string.
- Calls on internal `ParseInput` method which determines if the string is a host or path URI and calls the appropriate parser (`URIHostParser` or `RequestTargetParser`).

`std::string const& Get() const`
- Simplified getter for external users.
- **Returns**: parsed URI as a single string with appropriate prefixes for host and queries, e.g. "www.example.com/contact.php?where=here"

`std::string const& GetInputURI() const`
- **Returns**: original input URI string.

`std::string const& GetParsedURI() const`
- **Returns**: parsed URI as a single string with appropriate prefixes for host and queries.

`std::string const& GetHost() const`
- **Returns**: parsed host, e.g. "localhost".

`std::string const& GetPort() const`
- **Returns**: parsed port section of Host, e.g. "80".

`std::string GetHostWithPort() const`
- **Returns**: parsed host + port, e.g. "localhost:80".

`std::string const& GetPath() const`
- **Returns**: parsed path, e.g. "/contact.php".

`std::string const& GetQuery() const`
- **Returns**: parsed query, e.g. "where=here".

`void SetHost(std::string const& host)`
- Parses host string and sets private `_host` attribute.
- **Takes**: host URI string.
- Calls on internal `ParseInput` method which determines if the string is a host or path URI and calls the appropriate parser (`URIHostParser` or `RequestTargetParser`).

`void SetPath(std::string const& path)`
- Parses `path` string and sets private `_path` (and if applicable, _query) attribute.
- **Takes**: path URI string.
- Calls on internal `ParseInput` method which determines if the string is a host or path URI and calls the appropriate parser (`URIHostParser` or `RequestTargetParser`).

`void SetQuery(std::string const& query)`
- **Takes**: query URI string.
- **Does not** parse/validate input string. Assumes string is correct and sets private `_query` attribute.

### Example usage
```c
// string constructor
URI	uri("www.example.com");

std::cout << uri.GetHost() << std::endl; // outputs "www.example.com"
uri.SetPath("/hello.txt");
std::cout << uri.GetPath() << std::endl; // outputs "/hello.txt"
std::cout << uri.Get() << std::endl; // outputs "www.example.com/hello.txt"

// overloaded string assignment operator
uri = "/world.txt";

std::cout << uri.GetHost() << std::endl; // outputs nothing because assignment operator clears attributes
std::cout << uri.GetPath() << std::endl; // outputs "/world.txt"
```


# AStateParser << interface >>
- Abstract class template defining a state parsing algorithm as a template method.
- Inherited from by all Request-related parser classes.

### Public methods
```
template <typename State>
AStateParser(State starting_state, State ending_state)
```
- State constructor
- **Takes**: starting and ending state.

`size_t ParseString(std::string const& input_string)`
- Template method defining the state parsing algorithm that parses a string byte-by-byte (by default, can be customized by overriding concrete methods).
- **Takes**: string to parse.
- **Returns**: bytes read.

`bool IsDone()`
- **Returns**: true is parser has reached `end_state`, otherwise false.


# RequestParser class
- Use: parse request header.
- Inherits from AStateParser superclass.
- Can throw: 400 (Bad Request), 411 (Length Required).

### Public methods
`RequestParser(NginxConfig* config)`
- Config file constructor
- **Takes**: a pointer to the config file.

`size_t Parse(Request& request, string const& buffer)`
- **Takes**: reference to Request object (to fill) and request string for parsing.
- **Returns**: number of bytes read.
- Calls on parent class `AStateParser::ParseString()`.


# RequestLineParser class
- Use: parse request line string into individual components (method, target, version).
- Inherits from AStateParser superclass.
- Can throw: 400 (Bad Request), 501 (Not Implemented), 505 (HTTP Version Not Supported).

### Public methods
`size_t	Parse(Request& request, string const& input)`
- Parses input and fills attributes of Request, to which it keeps a pointer.
- **Takes**: a reference to Request (to fill) & the request line input string.
- **Returns**: number of bytes read.
- Calls on parent class `AStateParser::ParseString()`.


# RequestTargetParser class
- Use: parses origin-form URIs using finite state machine parsing algorithm.
- Inherits from AStateParser superclass.
- Friend class of URI, allowing it to push the parsed URI components.
- Can throw: 400 (Bad Request), 414 (URI Too Long).

### Public methods
`size_t Parse(URI& uri, string const& input)`
- Parses input and fills in appropriate fields of `URI` object (path, query).
- **Takes**: a reference to a URI object and the input string containing the request target URI.
- **Returns**: number of bytes read.
- Calls on parent class `AStateParser::ParseString()`.


# URIHostParser class
- Use: parses host URI string.
- Inherits from AStateParser superclass.
- Can throw: 400 (Bad Request).

### Public methods
`size_t	Parse(URI& uri, string const& input)`
- Parses input and when done, assigns parsed strings to applicable variables of `uri` object (i.e. host or port).
- **Takes**: a reference to a URI object & the input string containing the host URI.
- **Returns**: number of bytes read.
- Calls on parent class `AStateParser::ParseString()`.


# HeaderFieldParser class
- Use: parses input string into header field names and values.
- Inherits from AStateParser superclass.
- Can throw: 400 (Bad Request), 431 (Request Header Fields Too Large).

### Public methods
`size_t	Parse(HTTPMessage& message, string const& input)`
- Parses input and fills the header fields map in the HTTPMessage object.
- **Takes**: a reference to an HTTPMessage object (can be a Request or Response object) & the input string containing the header fields.
- **Returns**: number of bytes read.
- Calls on parent class `AStateParser::ParseString()`.


# RequestValidator class
- Use: validates parsed request by comparing it against config values for specific server/location block of config file.
- Can throw: 400 (Bad Request), 413 (Payload Too Large), 415 (Unsupported Media Type), 417 (Expectation Failed), 501 (Not Implemented).

### Public methods
`RequestValidator(NginxConfig* config, TargetConfig* target_config)`
- Config file constructor
- **Takes**: pointer to config file & pointer to the currently empty `TargetConfig` object in `Request`.

`HeaderStatus Process(Request& request)`
- Checks if specific headers and values are correctly-set.
- Calls on `TargetConfig::Setup` to fill in values of `TargetConfig` object for querying.
- Calls on `TargetConfig::IsAllowedMethod` and `::GetMaxBodySize` for validating.


# ChunkedParser class
- Use: parses chunked transfer-encoded request message.
- Inherits from AStateParser superclass.
- Can throw: 400 (Bad Request), 413 (Payload Too Large).

### Public methods
`size_t	Parse(Request& request, string const& input)`
- Parses input into Request's message_body attribute and header_fields map (if trailer fields are present).
- **Takes**: a reference to `Request` object & the input string containing the message.
- **Returns**: number of bytes read.
- Calls on parent class `AStateParser::ParseString()`.