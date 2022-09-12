# Getting The Resolved Path

After selecting a server block and a location block, we now have to define with paths are served to find the requested files and how to set up index files.

```
server {
    root /www/data;

    location / {
    }

    location /images/ {
    }
}
```

## Root Directive
The `root` directive specifies the root directory that will be used to search for a file. Nginx appends the request URI to the path specified by the root directive. This `root` can be declared in any level. The root that is declared in the server block will apply to all location blocks, unless a location block declares its own root directive.

## Index Directive
If a request ends with a slash, it will be treated as a request for a directory and we will look for a index file in the directory. The `index` directive defines the index file's name (default is `index.html`). If the request URI is `/images/some/path` , we deliver the file `/www/data/images/same/path/index.html` if it exists. If not we return HTTP code 404. 

You can list more than one filename in the `index` directive. Nginx searches for files in the specified order and will return the first one it finds.
```
location / {
    index index.html index.htm index;
}
```

## Autoindex Directive
<!-- autoindex is only used in cases where location URI ends with a slash -->

## Alias Directive

<!-- https://stackoverflow.com/questions/10631933/nginx-static-file-serving-confusion-with-root-alias -->
<!-- https://fedingo.com/nginx-alias-vs-root/ -->

<!-- 
NOTES:
- is index only used if a location block URI ends with a slash?
- is it ignored or is it an exception if this is put in a block that does not end with a slash
- ERROR: when root and alias in same location block, or even server block.
- are we going to redirect index appended URI requests to check location again
    - i.e. when the index ends with .php -> redirect to fastcgi block

if location block URI ends with / and index is NOT defined
do we throw an exception?
no: if index is not defined we append index.html to it, which is the default for index
 -->