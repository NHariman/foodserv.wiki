# RequestParser class
- Use: parse request header into its individual components (request method, request target, HTTP version, header fields, message body).

### Public methods
`RequestParser(char const* buffer)`
- Constructor taking a char array representing the request header and parses it.
- Calls on parent class `StateParser::ParseString`.

`void Parse(char const* buffer)`
- Takes request header as a char array and parses it.
- Calls on parent class `StateParser::ParseString`.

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
