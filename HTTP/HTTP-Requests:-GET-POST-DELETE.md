In order to interact with the server, specific methods may be used. In webserver, only the methods GET, POST and DELETE are implemented.
This wiki page will briefly explain what each method does, what a request example of this method may look like and how it is handled by the server.

### Index
- [GET](https://github.com/NHariman/foodserv/wiki/HTTP-Requests:-GET-POST-DELETE#http-get-request-method)
- [POST](https://github.com/NHariman/foodserv/wiki/HTTP-Requests:-GET-POST-DELETE#http-post-request-method)
- [DELETE](https://github.com/NHariman/foodserv/wiki/HTTP-Requests:-GET-POST-DELETE#http-delete-request-method)
- [curl requests](https://github.com/NHariman/foodserv/wiki/HTTP-Requests:-GET-POST-DELETE#using-curl-to-send-requests)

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
**Note:** In our implementation, when POST is executed on an existing resource it overwrites the existing resource, like PUT.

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


***


# Using Curl to send requests
Because this is a localhost website project, sending request through `curl` is the easiest way to interact with the server. Here are a few examples of how to use curl for the various methods mentioned:

## curl -X GET
GET has a couple of different ways to request things from the server

### GET JSON
To get JSON with Curl, you need to make an HTTP GET request and provide the Accept: application/json request header. The application/json request header is passed to the server with the curl -H command-line option and tells the server that the client is expecting JSON in response. If you do not provide an Accept request header, the server may respond with a different MIME type than JSON. The server specifies the returned data type with the Content-Type response header. In this Curl GET JSON example, we send an HTTP GET request to download the JSON from the ReqBin echo URL.
```
curl https://reqbin.com/echo/get/json
   -H "Accept: application/json" 
```

### GET request
To make a GET request using Curl, run the curl command followed by the target URL. Curl automatically selects the HTTP GET request method unless you use the -X, --request, or -d command-line option. In this Curl GET example, we send Curl requests to the ReqBin echo URL. The target URL is passed as the first command-line option. No additional Curl parameters are passed since in this Curl GET example, and we don't want to send additional HTTP headers to the server. 
```
curl https://reqbin.com/echo
```

### GET XML
An example of a Curl command to get XML data from the API endpoint. The Accept: application/xml request header tells the server that the Curl client expects an XML response. The Content-Type: application/xml response header informs the Curl that the server returned XML in the body of the server response. In this Curl GET XML example, we send a request to the ReqBin echo URL. 
```
curl https://reqbin.com/echo/get/xml
   -H "Accept: application/xml" 
```

## curl -X POST
Post has a few different types due to the request having a body. All will have an example listed here.

### curl POST body example
To post data in the body of a request message using Curl, you need to pass the data to Curl using the -d or --data command line switch. The Content-Type header indicates the data type in the body of the request message. This header is required by the server to correctly interpret and process the data in the body of the POST message. For example, if you send JSON to the server, you must specify the data type in the body using the Content-Type: application/json header. 
```
curl -X POST https://reqbin.com/echo/post/json 
   -H "Content-Type: application/json"
   -d '{"productId": 123456, "quantity": 100}'  
```

### curl POST File example
To post a file with Curl, use the -d or -F command-line options and start the data with the @ symbol followed by the file name. To send multiple files, repeat the -F option several times. Curl will automatically provide the Content-Type header based on the file extension, but you can indicate a custom Content-Type header using the -H command-line option. The file will be sent using the HTTP POST method. You can specify a different HTTP method using the -X command line parameter.
```
curl -d @data.json https://reqbin.com/echo/post/json
```

### curl POST form example
To post form data with Curl, you can use one of two command-line parameters: -F (--form) or -d (--data). The -F command-line parameter sends form data with the multipart/form-data content type, and the -d command-line parameter sends form data with the application/x-www-form-urlencoded content type. In this Curl POST Form example, we are sending a form to the ReqBin echo URL.
```
curl -X POST https://reqbin.com/echo/post/form
   -H "Content-Type: application/x-www-form-urlencoded" 
   -d "param1=value1&param2=value2" 
```

### curl POST XML example
To post XML using Curl, you need to pass XML data to Curl with the -d command line parameter and specify the data type in the body of the POST request message using the -H Content-Type: application/xml command line parameter. In this Curl POST XML example, we also pass the Accept: application/xml request header to tell the server that the Curl client expects XML from the server.
```
curl -X POST https://reqbin.com/echo/post/xml
   -H "Content-Type: application/xml"
   -H "Accept: application/xml"
   -d "<Request><Login>my_login</Login><Password>my_password</Password></Request>"
```

### curl POST JSON example
To post JSON data using Curl, you need to set the Content-Type of your request to application/json and pass the JSON data with the -d command line parameter. The JSON content type is set using the -H "Content-Type: application/json" command line parameter. JSON data is passed as a string. Double quotes in JSON must be escaped with the backslash "\" on Windows computers. In this Curl POST JSON example, we send JSON to the ReqBin echo URL. 
```
curl -X POST https://reqbin.com/echo/post/json
   -H 'Content-Type: application/json'
   -d '{"login":"my_login","password":"my_password"}'
```

## curl -X DELETE
To make a DELETE request using Curl, you need to use the -X DELETE command-line option followed by the target URL. To pass additional headers to the HTTP server, use the -H command-line option. The "Accept: application/json" header tells the server that the client expects JSON data in response. In this Curl DELETE example, we send a request to the ReqBin echo URL.
```
curl -X DELETE http://reqbin.com/sample/delete/json?id=1
     -H "Accept: application/json"
```
# Additional Info
[the HTTP GET request method](https://reqbin.com/Article/HttpGet)

[HTTP GET request example using curl](https://reqbin.com/req/nfilsyk5/get-request-example)

[the HTTP POST request method](https://reqbin.com/Article/HttpPost)

[HTTP POST request example using curl](https://reqbin.com/req/zvtstmpb/post-request-example)

[the HTTP DELETE request method](https://reqbin.com/Article/HttpDelete)

[HTTP DELETE request example using curl](https://reqbin.com/req/cvy4trgb/delete-request-example)

**curl examples**

[GET request](https://reqbin.com/req/c-1n4ljxb9/curl-get-request-example)

[GET JSON](https://reqbin.com/req/c-vdhoummp/curl-get-json-example)

[GET XML](https://reqbin.com/req/c-eanbjsr1/curl-get-xml-example)

[POST JSON](https://reqbin.com/req/c-dwjszac0/curl-post-json-example)

[POST File](https://reqbin.com/req/c-dot4w5a2/curl-post-file)

[POST Form](https://reqbin.com/req/c-sma2qrvp/curl-post-form-example)

[POST XML](https://reqbin.com/req/c-yzrfjhug/curl-post-xml-example)

[DELETE](https://reqbin.com/req/c-1dw4uds4/curl-delete-request-example)
