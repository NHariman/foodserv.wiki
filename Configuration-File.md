# When is something a valid nginx config file
Because our server is based on nginx config files, we use the nginx command to check if a config file is valid or not.
To do that, nginx must be installed on the system and then one can do:
`nginx -c {Path_to_config_file_starting_from_root} -t`

# Configuration File Components:
Every configuration file MUST start with a server context, anything outside of a server context will be seen as a mistake and the file will not be deemed valid.

# Server Context
The block contains the server configuration files for a server block for a website.

## Contains:
- listen (default: 80), tells NGINX the hostname/IP and the TCP port where it should listen for HTTP connections
    - if multiple listens to the same port occur the file will fail
```
listen 80;
```
- server_name (default: localhost), allows multiple domains to be served from a single IP address. Ideally, it should be created per domain or site. based on the request header it receives, the server decides which domain to serve.
```
server_name localhost www.localhost;
```
- root, takes string (default: /var/www/html)
```
root /var/www/html;
```
- index (default: index.html)
```
index index.php index.html index.htm index.nginx-debian.html;
```
- client_max_body_size (default: 1)
```
client_max_body_size 64M;
```
- error_page (default: empty)
```
error_page 404             /404.html;
error_page 500 502 503 504 /50x.html;
```
- autoindex (default: off)
```
autoindex off;
```
- return (default: empty)
```
return 301 http://info.cern.ch/;
```
- Location Context (default: "`/ {}`")
```
               location / {
                       autoindex on;
                       root /a_place;
                       index a_name;
                       allowed_methods GET;
                       client_max_body_size 5M;
                       return 301 http://info.cern.ch/;
               }
```

# Location Context
A Location block covers requests for specific files and folders. It also allows NGINX to respond to requests for resources within the server. If a directive is not set in a Location, the value of the Server will be used. Except for with Location specific Directives like `cgi_pass` and `allowed_method`.

Multiple location blocks can be found inside a server block. However, in the event of duplicate uri names, an error is thrown.

## Contains
- uri, literal string before the {} part [(more info here)](https://www.plesk.com/blog/various/nginx-configuration-guide/), unlike nginx which accepts uri's without the leading slash, this webserv project _requires_ the loading slash before a uri definition.
example:
```
location /uri {} // GOOD

location uri {} // BAD
```
Depending on the uri style a directory or a file can be indicated
```
location /uri {} // an exact url

location /uri/ {} // a directory, in this case, one must find an index file within that directory.
```
- root, indicates which folder to start looking for files in
```
root /var/www/html;
```
- index, indicates which index files to select
```
index index.php index.html index.htm index.nginx-debian.html;
```
- client_max_body_size
```
client_max_body_size 64M;
```
- autoindex
```
autoindex off;
```
- allowed_methods, (default GET: false, POST: false, DELETE: false). A custom keyword for webserver that allows a user to specify what methods are allowed within said location block. On default, no methods are allowed and the string will be empty. Only the methods GET, POST and DELETE are implemented.
example:
```
allowed_methods GET POST DELETE ;
```
- cgi_pass (default: not set)
    - cgi_pass tells nginx to forward requests from clients to a backend server. It is a custom directive derived from an old nginx functionality that takes two arguments, the first is the file extension and the second is the uri towards what program is used to run the script. It can be set in two ways:
    - two arguments (extension, executable), CGI will check if the requested CGI url matches the extension allowed and will execute that.
    - one argument (executable), checks if the CGI url matches the executable name/path and executes.
[(more info here)](https://www.digitalocean.com/community/tutorials/understanding-and-implementing-fastcgi-proxying-in-nginx) [(and here)](https://www.garshol.priv.no/download/text/http-tut.html)
 examples:
 ```
cgi_pass .py /path/to/executable;
OR
cgi_pass ./executable.cgi;

```
- return, takes a return code and an url
example:
```
return 301 http://info.cern.ch/;
```

# Example of a config file:
This is the default configuration file used by the server, found in `config_files/default.conf`
```
server{
               listen 80;
               server_name localhost www.localhost;

               root /var/www/html;

               # Add index.php to the list if you are using PHP
               index index.php index.html index.htm index.nginx-debian.html;

               location / {
                       autoindex on;
                       root /a_place;
                       index a_name;
                       allowed_methods GET;
                       client_max_body_size 5M;
                       return 301 http://info.cern.ch/;
               }
              location /test {
                       autoindex on;
               }

               location /cgi-bin {
                     cgi_pass .py /usr/bin/python3;
              }
               client_max_body_size 64M;
               autoindex off;
               return 301 http://info.cern.ch/;
}
```

# Variables to implement ($var)
`$uri` - the URI that nginx is currently processing. Contains the normalised URI (Uniform resource identifier).
For example, the URL http://example.org/wiki/Main_Page refers to a resource identified as /wiki/Main_Page (the URI).

# Comments
Comments are defined with a `#`, anything after the `#` and before a newline will be ignored.
ie.
```
this won't be ignored # but this will be
```
# TREE
<img src="https://cdn.discordapp.com/attachments/856460136758771726/990966854396821564/image_1.png">

# Information on NGINX config files:
[how to configure nginx](https://www.linode.com/docs/guides/how-to-configure-nginx/)

[NGINX http configuration](https://www.digitalocean.com/community/tutorials/understanding-the-nginx-configuration-file-structure-and-configuration-contexts#the-http-context)

[Understanding and implementing fastcgi proxy in nginx](https://www.digitalocean.com/community/tutorials/understanding-and-implementing-fastcgi-proxying-in-nginx)

[Nginx location directive](https://www.keycdn.com/support/nginx-location-directive)

[NGINX Error Codes](https://www.nginx.com/resources/wiki/extending/api/http/)

[All http status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)