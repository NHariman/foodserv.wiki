# Resolving a request
 <!--
 - explain what is checked in the config file
 - server selection
 - location selection
 - getting the final path
    - index
    - uri uri tryfiles
    - aliassing
    - root
 -->

When getting a http request, we look at the configuration file how to handle this.

<hr>

### Server Selection
As a configuration file can have multiple server blocks defined, we first need to look which server block we need for the incoming request:

#### [Server Selection](./Serverblock-Selection.md)

<hr>

### Location Selection
Within a server block, there can be multiple location blocks. For more information on location blocks and how to we select the correct one for the incoming request:
#### [Location Selection](./Location-Selection.md)

<hr>

### Getting the final path
When the location block is selected, we need to get the final path where to look for the HTML files that we will serve the client. To do this, we need to look at multiple directives like root, alias and index:
#### [Resolved Path](./Resolved-Path.md)