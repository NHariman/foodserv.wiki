# Request class
- Takes request, calls parser on it, and keeps track of components (request method, request target, HTTP version, header fields, message body) as well as bytes read.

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

`string GetMethod() const`
- **Returns**: parsed request method.

`string GetTargetString() const`
- **Returns**: parsed request target URI as a single string (after percent-decoding if applicable).
- Calls on `URI::Get()`.

`URI const& GetTargetURI() const`
- **Returns**: const-reference to private URI variable.
- `URI` object contains the request target host, path, and query.

`string GetVersion() const`
- **Returns**: parsed HTTP version as a string, e.g. "HTTP/1.1".

`string GetField(string field_name) const`
- **Takes**: name of header field (**case-insensitive**).
- **Returns**: value of said header field.
- OR returns macro `NO_VAL` if no such header field found. Macro is defined as "NO SUCH HEADER FIELD" in `request_parser.hpp`.
- Use: `string host_val = request_parser.GetField("host")`

`typename Request::FieldsMap const& GetFields() const`
- **Returns**: const-reference to private map<string,string> variable.
- `FieldsMap` contains the request header fields and values.

`string GetMessageBody() const`
- **Returns**: parsed message body.

`Request::Status GetStatus() const`
- **Returns**: current status of request (Bad, Complete, Incomplete, or Expect).

`int GetStatusCode() const`
- **Returns**: error code in case of error.

`void SetStatus(Request::Status status)`
- Sets private `_status` variable to `status`.
- **Takes**: new status value.

`void SetTargetHost(string const& host)`
- Sets request target `URI` object member `_host` to `host`.
- **Takes**: host string.
- Calls on `URI::SetHost(string)` which parses input and checks if it's a valid host string.

`void SetFinalTargetPath(string const& target_path)`
- Sets request target `URI` object member `_path` to `target_path`, which should be final path which server searches for file.
- **Takes**: target path which has been resolved with config file directives.

### Example usage
```c
// c-string constructor
// initialize NginxConfig
Request request(&config);
request.Parse("GET /hello.txt HTTP/1.1\r\nHost: www.example.com\r\n\r\n");

std::cout << request.GetTargetString() << std::endl; // outputs "/hello.txt"
std::cout << request.GetField("host") << std::endl; // outputs "www.example.com"
```


# URI class
- Use: parse URI string into its individual components (host, port, path, query).

### Public methods
`URI(string const& uri_string)`
- String constructor
- **Takes**: origin-form URI string and parses it.
- Calls on internal `ParseInput` method which determines if the string is a host or path URI and calls the appropriate parser (`URIHostParser` or `RequestTargetParser`).

`URI(URI const& other)`
- Copy constructor

`URI& operator=(string const& uri_string)`
- Overloaded assignment operator; alternative to string constructor.
- **Takes**: origin-form URI string, clears any currently-filled components, and parses the new string.
- Calls on internal `ParseInput` method which determines if the string is a host or path URI and calls the appropriate parser (`URIHostParser` or `RequestTargetParser`).

`string Get() const`
- Simplified getter for external users.
- **Returns**: parsed URI as a single string with appropriate prefixes for host and queries, e.g. "www.example.com/contact.php?where=here"

`string GetInputURI() const`
- **Returns**: original input URI string.

`string GetParsedURI() const`
- **Returns**: parsed URI as a single string with appropriate prefixes for host and queries.

`string GetHost() const`
- **Returns**: parsed host, e.g. "localhost".

`string GetPort() const`
- **Returns**: parsed port section of Host, e.g. "80".

`string GetHostWithPort() const`
- **Returns**: parsed host + port, e.g. "localhost:80".

`string GetPath() const`
- **Returns**: parsed path, e.g. "/contact.php".

`string GetQuery() const`
- **Returns**: parsed query, e.g. "where=here".

`void SetHost(string const& host)`
- Parses host string and sets private `_host` attribute.
- **Takes**: host URI string.
- Calls on internal `ParseInput` method which determines if the string is a host or path URI and calls the appropriate parser (`URIHostParser` or `RequestTargetParser`).

`void SetPath(string const& path)`
- Parses `path` string and sets private `_path` (and if applicable, _query) attribute.
- **Takes**: path URI string.
- Calls on internal `ParseInput` method which determines if the string is a host or path URI and calls the appropriate parser (`URIHostParser` or `RequestTargetParser`).

`void SetQuery(string const& query)`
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

`size_t ParseString(string const& input_string)`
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
`size_t	Parse(RequestLine& request_line, string const& input)`
- Parses input and fills RequestLine struct, to which it keeps a pointer.
- **Takes**: a reference to RequestLine struct (to fill) & the request line input string.
- **Returns**: number of bytes read.
- Calls on parent class `AStateParser::ParseString()`.
- Private TargetHandler method calls on `URI` assignment operator, which calls on `RequestTargetParser::Parse()`.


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
`size_t	Parse(map<string, string>& fields, string const& input)`
- Parses input and pushes field name/value pairs to the header fields map, to which it keeps a pointer.
- **Takes**: a reference to header fields map & the input string containing the header fields.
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
- Parses input into `request->_msg_body` and `_header_fields` (if trailer fields are present).
- **Takes**: a reference to `Request` object & the input string containing the message.
- **Returns**: number of bytes read.
- Calls on parent class `AStateParser::ParseString()`.