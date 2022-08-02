# What is it?
The response header contains the location of the source that has been requested by the client.
For example, if a client sent a GET request to the server, the header will return information about the whereabouts of the information requested in the GET request.

(see: [HTTP Requests: GET POST DELETE](https://github.com/NHariman/foodserv/wiki/HTTP-Requests:-GET-POST-DELETE) for more information about sending requests and receiving responses from a server)

## Response headers for GET
Example of a response header after a GET request:
```
HTTP/1.1 200 OK
Connection: keep-alive
Content-Encoding: gzip
Content-Type: text/html; charset=utf-8
Transfer-Encoding: chunked

<!DOCTYPE html>
......
</html>
```

The important headers are:
- `Content-Type` which is used to indicate the media type of the resource. The media type is a string sent along with the file indicating the format for the file. ie. image/png or image/jpg
	
# Types of Reponse headers:

## Accept-Ranges : range-unit | none
The Accept-Ranges response-header field allows the server to indicate its acceptance of range requests for a resource.

## Age : delta-seconds

The Age response-header field conveys the sender's estimate of the amount of time since the response (or its revalidation) was generated at the origin server. Non-negative decimal integers respresenting time in seconds.
An HTTP/1.1 server that includes a cache must include an Age header field in every response generated from its own cache.

## ETag : entity-tag

The ETag response-header field provides the current value of the entity tag for the requested variant. 

## Location : absoluteURI

The Location response-header field is used to redirect the recipient to a location other than the Request-URI for completion.
The Content-Location header field differs from Location in that the Content-Location identifies the original location of the entity enclosed in the request.

## Proxy-Authenticate

The Proxy-Authenticate response-header field must be included as a part of a 407 (Proxy Authentication Required) response.

## Retry-After : HTTP-date | delta-seconds

The Retry-After response-header field can be used with a 503 (Service Unavailable) response to indicate how long the service is expected to be unavailable to the requesting client.

## Server : product | comment

The Server response-header field contains information about the software used by the origin server to handle the request.

## Set-Cookie (We're not doing this though)

## Vary : field-name

The Vary response-header field specifies that the entity has multiple sources and may therefore vary according to the specified list of request header(s). You can specify multiple headers separated by commas and a value of asterisk "*" signals that unspecified parameters are not limited to the request-headers. Here field names are case-insensitive.

## WWW-Authenticate : challenge

The WWW-Authenticate response-header field must be included in 401 (Unauthorized) response messages. The field value consists of at least one challenge that indicates the authentication scheme(s) and parameters applicable to the Request-URI. WWW- Authenticate field value might contain more than one challenge, or if more than one WWW-Authenticate header field is provided, the contents of a challenge itself can contain a comma-separated list of authentication parameters. 

# Additional information

[Response Header by Mozilla](https://developer.mozilla.org/en-US/docs/Glossary/Response_header)

[types of header fields](https://www.tutorialspoint.com/http/http_header_fields.htm)

[response header: content-type](https://www.geeksforgeeks.org/http-headers-content-type/)