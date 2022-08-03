# RequestParser class
- Use: parse request header into its individual components (request method, request target, HTTP version, header fields, message body).
- Inherits from StateParser superclass.
- Can throw: 400 (Bad Request).

### Public methods
`RequestParser(char const* buffer)`
- C-string constructor
- **Takes**: the request header as a char array and parses it.
- Calls on parent class `StateParser::ParseString()`.

`size_t Parse(char const* buffer)`
- Alternative to c-string constructor.
- **Takes**: request header as a char array and parses it.
- **Returns**: number of bytes read.
- Calls on parent class `StateParser::ParseString()`.

`string GetMethod() const`
- **Returns**: parsed request method.

`string GetTarget() const`
- **Returns**: parsed request target URI as a single string (after percent-decoding if applicable).
- Calls on `URI::Get()`.

`URI const& GetURI() const`
- **Returns**: const-reference to URI object.

`string GetVersion() const`
- **Returns**: parsed HTTP version as a string, e.g. "HTTP/1.1".

`string GetField(string field_name) const`
- **Takes**: name of header field (case-insensitive).
- **Returns**: value of said header field.
- OR returns macro `NO_VAL` if no such header field found. Macro is defined as "NO SUCH HEADER FIELD" in `request_parser.hpp`.
- Use: `string host_val = request_parser.GetField("host")`

`string GetMessageBody() const`
- **Returns**: parsed message body.

### Example usage
```c
try {
    // c-string constructor option
    RequestParser parser1("GET /hello.txt HTTP/1.1\r\nHost: www.example.com\r\n\r\n");
    std::cout << parser1.GetTarget() << std::endl; // outputs "/hello.txt"
    std::cout << parser1.GetField("host") << std::endl; // outputs "www.example.com"

    // alternative to c-string constructor
    RequestParser parser2;
    parser2.Parse("GET /world.txt HTTP/1.1\nHost: www.example.net\n\r\n");
    std::cout << parser2.GetField("Host") << std::endl; // outputs "www.example.net"
}
```


# RequestLineParser class
- Use: parse request line string into individual components (method, target, version).
- Inherits from StateParser superclass.
- Can throw: 400 (Bad Request), 501 (Not Implemented), 505 (HTTP Version Not Supported).

### Public methods
`size_t	Parse(RequestLine& request_line, string const& input)`
- **Takes**: a reference to RequestLine struct (to fill) & the request line input string.
- Parses input and fills RequestLine struct, to which it keeps a pointer.
- **Returns**: number of bytes read.
- Calls on parent class `StateParser::ParseString()`.
- Private TargetHandler method calls on `URI` assignment operator, which calls on `RequestTargetParser::Parse()`.


# URI class
- Use: parse URI string into its individual components (host, path, query).

### Public methods
`URI(string const& uri_string)`
- String constructor
- **Takes**: origin-form URI string and parses it.
- Calls on `RequestTargetParser::Parse()`.

`URI& operator=(string const& uri_string)`
- Overloaded assignment operator; alternative to string constructor.
- **Takes**: origin-form URI string, clears any currently-filled components, and parses the new string.
- Calls on `RequestTargetParser::Parse()`.

`string Get() const`
- Simplified getter for external users.
- **Returns**: parsed URI as a single string with appropriate prefixes for host and queries, e.g. "www.example.com/contact.php?where=here"

`string GetInputURI() const`
- **Returns**: original input URI string.

`string GetParsedURI() const`
- **Returns**: parsed URI as a single string with appropriate prefixes for host and queries.

`string GetHost() const`
- **Returns**: parsed host, e.g. "www.example.com".

`string GetPath() const`
- **Returns**: parsed path, e.g. "/contact.php".

`string GetQuery() const`
- **Returns**: parsed query, e.g. "where=here".

`void SetHost(string const& host)`
- **Takes**: host URI string.
- Parses it and sets private `_host` attribute.

`void SetPath(string const& path)`
- **Takes**: path URI string.
- Parses it and sets private `_path` (and if applicable, _query) attribute.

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


# RequestTargetParser class
- Use: parses origin-form URIs using finite state machine parsing algorithm.
- Inherits from StateParser superclass.
- Friend class of URI, allowing it to push the parsed URI components.
- Can throw: 400 (Bad Request), 414 (URI Too Long).

### Public methods
`size_t Parse(URI& uri, string const& input)`
- **Takes**: a reference to a URI object and the input string containing the request target URI.
- Parses input and fills in appropriate fields of `URI` object (path, query).
- **Returns**: number of bytes read.
- Calls on parent class `StateParser::ParseString()`.


# HeaderFieldParser class
- Use: parses input string into header field names and values.
- Inherits from StateParser superclass.
- Can throw: 400 (Bad Request), 431 (Request Header Fields Too Large).

### Public methods
`size_t	Parse(map<string, string>& fields, string const& input)`
- **Takes**: a reference to a map (to fill) & the input string containing the header fields.
- Parses input and pushes field name/value pairs to the map, to which it keeps a pointer.
- **Returns**: number of bytes read.
- Calls on parent class `StateParser::ParseString()`.


# URIHostParser class
- Use: parses host URI string.
- Inherits from StateParser superclass.
- Can throw: 400 (Bad Request).

### Public methods
`size_t	Parse(string& uri_host, string const& input)`
- **Takes**: a reference to a string (to fill) & the input string containing the host URI.
- Parses input and when done, assigns parsed string to `uri_host` string.
- **Returns**: number of bytes read.
- Calls on parent class `StateParser::ParseString()`.