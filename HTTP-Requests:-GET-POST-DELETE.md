In order to interact with the server, specific methods may be used. In webserver, only the methods GET, POST and DELETE are implemented.
This wiki page will briefly explain what each method does, what a request example of this method may look like and how it is handled by the server.

### Index
- [GET](https://github.com/NHariman/foodserv/wiki/HTTP-Requests:-GET-POST-DELETE#http-get-request-method)
- [POST](https://github.com/NHariman/foodserv/wiki/HTTP-Requests:-GET-POST-DELETE#http-post-request-method)
- [DELETE](https://github.com/NHariman/foodserv/wiki/HTTP-Requests:-GET-POST-DELETE#http-delete-request-method)

## HTTP GET Request Method
The GET method is a means for requesting data from the server, it can only fetch data and cannot send data in the body of the message.
A GET request should have no other effect on the server other than fetching a copy of the desired data.

### Usage
GET is used to request a resource from the server. It cannot *change* any data on the server, aka, the server cannot change state under a GET request. HTTP headers CAN be sent with a GET request for example for:
- authorisation (authorisation header)
- cookies (cookie header)
- additional details about the request (custom headers)

By default a browser sends the following headers on every request:
- Accept
- Accept-Encoding
- User-Encoding
- User-Agent
- Referer HTTP

GET *cannot* have a message body, however it can still send data to the server using URL parameters. Meaning there is a maximum of 2000 characters (depending on the browser), which is the size of an URL. Identical GET request should wield identical results.

### GET request examples:
When performing a GET request, the browser sends the following GET request to the server:
On Chrome:
```
GET / HTTP/1.1
Host: reqbin.com
Connection: keep-alive
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/79.0.3945.88 Safari/537.36
Upgrade-Insecure-Requests: 1
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Accept-Language: en-US,en;q=0.9
Accept-Encoding: gzip, deflate
```

On Firefox:
```
GET / HTTP/1.1
Host: reqbin.com
Connection: keep-alive
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:71.0) Gecko/20100101 Firefox/71.0
Upgrade-Insecure-Requests: 1
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
```

The server then responds with the following:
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

Note that the `Accept-Encoding` header in the browser request specifies what compression algorithms the client (server) can understand. If a method is selected, the used method should be returned in the `Content-Encoding` response header.

## HTTP POST request method
The POST method request is used for things like submitting login or contact forms, or uploading files and images to the server.
It is designed to send data to the server via an HTTP client. The POST method requests the webserver to accept the data enclosed in the body of the POST message.

### Usage
POST is used to either create or add a resource on the server, typically speaking, it adds a new resource to the server while PUT replaces an existing resource. An example of the POST usage is a browser submitting HTML form data to the server, or submitting data using jQuery/AJAX requests. POST also alters/change the server state, unlike GET or HEAD.

### POST request examples
When using the POST request, the user must provide `Content-Type` and the `Content-Length` HTTP header. These indicate the type and size of the data in the POST message and helps the server interpret and process the sent data correctly. Alternatively, you can omit the `Content-Length` header in exchange for the `Transfer-Encoding` header. 
If the `Content-Length` and `Transfer-Encoding` header are missing, then the connection MUST close at the end of the response.

an example of a POST request header would look like:
```
POST /post HTTP/1.1
Content-Type: application/json
Content-Length: 1024
Host: reqbin.com
```

Next to the header, the POST request also needs a body, which includes the data and also specify the MIME type of the data with the `Content-Type` header.
The POST method can also send data to the server using the URL parameters, but then you are limited to the maximum size of an URL (about 2000 characters).
Multiple identical POST requests may affect the state of the server.
A full example of a POST request with body can be found below, the body contains a request to send JSON data to the server.
```
POST /echo/post/json HTTP/1.1
Authorization: Bearer mt0dgHmLJMVQhvjpNXDyA83vA_Pxh33Y
Accept: application/json
Content-Type: application/json
Content-Length: 85
Host: reqbin.com

{
   "Id": 12345,
   "Customer": "John Smith",
   "Quantity": 1,
   "Price": 10.00
}
```

A Response from the server would look like this:
```
HTTP/1.1 200 OK
Content-Length: 19
Content-Type: application/json

{"success":"true"}
```

## HTTP DELETE request method
The DELETE request method is used to delete resources from a server.

### Usage
DELETE deletes a resource from the server, unlike GET it is able to change the server state.
The DELETE method does not need a body, sending a body may cause some servers to reject the request. However, URL parameters can be used to send data, usually this is then the ID of the resource one wants to delete.
Multiple identical DELETE requests has the same effect on the server and cannot affect the state or cause additional side effects.

### DELETE request examples
An example of a DELETE request sent to the server can look like:
```
DELETE /echo/delete/json HTTP/1.1
Authorization: Bearer mt0dgHmLJMVQhvjpNXDyA83vA_PxH23Y
Accept: application/json
Content-Type: application/json
Content-Length: 19
Host: reqbin.com
```

Upon which the server will return:
```
HTTP/1.1 200 OK
Content-Length: 19
Content-Type: application/json

{"success":"true"}
```

*Please Note!* A successful response MUST be 200 (OK) if the server response includes a message body, 202 (Accepted) if the DELETE action has not yet been performed, or 204 (No content) if the DELETE action has been completed but the response does not have a message body.

# Additional Info
[the HTTP GET request method](https://reqbin.com/Article/HttpGet)

[HTTP GET request example using curl](https://reqbin.com/req/nfilsyk5/get-request-example)

[the HTTP POST request method](https://reqbin.com/Article/HttpPost)

[HTTP POST request example using curl](https://reqbin.com/req/zvtstmpb/post-request-example)

[the HTTP DELETE request method](https://reqbin.com/Article/HttpDelete)

[HTTP DELETE request example using curl](https://reqbin.com/req/cvy4trgb/delete-request-example)