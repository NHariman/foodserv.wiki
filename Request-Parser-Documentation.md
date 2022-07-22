# RequestParser class
- Inherits from StateParser superclass.
- Use: parse request header into its individual components (request method, request target, HTTP version, header fields, message body).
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

`string GetMethod()`
- **Returns**: parsed request method.

`string GetTarget()`
- **Returns**: parsed request target URI as a single string (after percent-decoding if applicable).
- Calls on `URI::Get()`.

`string GetVersion()`
- **Returns**: parsed HTTP version as a string, e.g. "HTTP/1.1".

`string GetField(string field_name)`
- **Takes**: name of header field (case-insensitive).
- **Returns**: value of said header field.
- OR returns macro `NO_VAL` if no such header field found. Macro is defined as "NO SUCH HEADER FIELD" in `request_parser.hpp`.
- Use: `string host_val = request_parser.GetHeaderFieldValue("host")`

`string GetMessageBody()`
- **Returns**: parsed message body.


# RequestLineParser class
- Inherits from StateParser superclass.
- Use: parse request line string into individual components (method, target, version).
- Can throw: 400 (Bad Request), 501 (Not Implemented), 505 (HTTP Version Not Supported).

### Public methods
`size_t	Parse(RequestLine& request_line, string const& input)`
- **Takes**: a reference to RequestLine struct (to fill) & the request line input string.
- Parses input and fills RequestLine struct, to which it keeps a pointer.
- **Returns**: number of bytes read.
- Calls on parent class `StateParser::ParseString()`.
- Private TargetHandler method calls on `URI` assignment operator, which calls on `RequestTargetParser::Parse()`.


# RequestTargetParser class
- Inherits from StateParser superclass.
- Use: parses origin-form URIs using finite state machine parsing algorithm.
- Can throw: 400 (Bad Request), 414 (URI Too Long).

### Public methods
`size_t Parse(URI& uri, string const& input)`
- **Takes**: a reference to a URI object and the input string containing the request target URI.
- Parses input and fills in appropriate fields of `URI` object (path, query). [Note: host parsing not yet implemented]
- **Returns**: number of bytes read.
- Calls on parent class `StateParser::ParseString()`.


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

`string Get()`
- Simplified getter for external users.
- **Returns**: parsed URI as a single string with appropriate prefixes for host and queries, e.g. "//www.example.com/contact.php?where=here"

`string GetInputURI()`
- **Returns**: original input URI string.

`string GetParsedURI()`
- **Returns**: parsed URI as a single string with appropriate prefixes for host and queries.

`string GetHost()`
- **Returns**: parsed host, e.g. "www.example.com".

`string GetPath()`
- **Returns**: parsed path, e.g. "/contact.php".

`string GetQuery()`
- **Returns**: parsed query, e.g. "where=here".


# HeaderFieldParser class
- Inherits from StateParser superclass.
- Use: parses input string into header field names and values.
- Can throw: 400 (Bad Request), 431 (Request Header Fields Too Large).

### Public methods
`size_t	Parse(map<string, string>& fields, string const& input)`
- **Takes**: a reference to a map (to fill) & the input string containing the header fields.
- Parses input and pushes field name/value pairs to the map, to which it keeps a pointer.
- **Returns**: number of bytes read.
- Calls on parent class `StateParser::ParseString()`.