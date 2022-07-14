# RequestParser class
- Inherits from StateParser superclass.
- Use: parse request header into its individual components (request method, request target, HTTP version, header fields, message body).
- Can throw: 400 (Bad Request), 501 (Not Implemented), 505 (HTTP Version Not Supported).

### Public methods
`RequestParser(char const* buffer)`
- C-string constructor
- Takes the request header as a char array and parses it.
- Calls on parent class `StateParser::ParseString()`.

`void Parse(char const* buffer)`
- Alternative to c-string constructor.
- Takes request header as a char array and parses it.
- Calls on parent class `StateParser::ParseString()`.

`string GetMethod()`
- Returns parsed request method.

`string GetTarget()`
- Returns parsed request target URI as a single string (after percent-decoding if applicable).
- Calls on `URI::Get()`.

`string GetVersion()`
- Returns parsed HTTP version as a string, e.g. "HTTP/1.1".

`string GetHeaderFieldValue(string field_name)`
- Takes name of header field (case-insensitive).
- Returns value of said header field.
- OR returns macro `NO_VAL` if no such header field found. Macro is defined as "NO SUCH HEADER FIELD" in `request_parser.hpp`.
- Use: `string host_val = request_parser.GetHeaderFieldValue("host")`

`string GetMessageBody()`
- Returns parsed message body.


# URI class
- Use: parse URI string into its individual components (host, path, query).

### Public methods
`URI(string const& uri_string)`
- String constructor
- Takes origin-form URI string and parses it.
- Calls on `RequestTargetParser::Parse()`.

`URI& operator=(string const& uri_string)`
- Overloaded assignment operator; alternative to string constructor.
- Takes origin-form URI string, clears any currently-filled components, and parses the new string.
- Calls on `RequestTargetParser::Parse()`.

`string Get()`
- Simplified getter for external users.
- Returns parsed URI as a single string with appropriate prefixes for host and queries, e.g. "//www.example.com/contact.php?where=here"

`string GetInputURI()`
- Returns original input URI string.

`string GetParsedURI()`
- Returns parsed URI as a single string with appropriate prefixes for host and queries.

`string GetHost()`
- Returns parsed host, e.g. "www.example.com".

`string GetPath()`
- Returns parsed path, e.g. "/contact.php".

`string GetQuery()`
- Returns parsed query, e.g. "where=here".


# RequestTargetParser class
- Inherits from StateParser superclass.
- Use: parses origin-form URIs using finite state machine parsing algorithm.
- Can throw: 400 (Bad Request), 414 (URI Too Long).

### Public methods
`void Parse(URI& uri, string const& uri_string)`
- Takes URI string, parses it, and fills in appropriate fields of `URI` object.
- Calls on parent class `StateParser::ParseString()`.