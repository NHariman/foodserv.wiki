# How to use NginxConfig class to get the configuration data.

After loading in the nginx-esque configuration file, the data is parsed, tokenized and validated via the various subclasses. Each subclass has their own available public methods for use. Below is a short summary of the available getters per class. For full explanation on how a basic configuration file works see [config file](https://github.com/NHariman/foodserv/wiki/Config-file)

All classes are entirely written in coplien form in order for easy copying into other variables and default constructors are available for easy copying.

## NginxConfig

NginxConfig class is the main class which hosts the server contexts and their subsequent location contexts. This will act as the main entry point.
From the nginx class, using a `host` and a `target` various directives can be queried directly.

### IMPORTANT! Always check if something has been set before using a get method ###
 ```c++
 bool	IsSetInHost(std::string host, std::string directive) const;
 bool	IsSetInTarget(std::string host, std::string target, std::string directive) const;
 ```
is used to check if a particular directive has been set, this is especially important for `fastcgi_pass`, `return` and `error_page` in LocationContext (target) and `return` and `error_page` in ServerContext (host).

**Smart getters**
These getters take a `host` and a `target` and will return the appropriate directive baesd on these values. ie. "localhost" as host and "/" as target will search for `localhost` in the various `server_name` directives in the various servers and select the first matching server, it will then look for `/` in location contexts. 

The getter will first check if the directive has been set in the target location context, and if so, return the location value of the directive. Otherwise it will return the default server context value of the directive OR throw an error if it is being misused.

```c++
// gets root
std::string					GetRoot(std::string host, std::string target) const;

// gets index
std::vector<std::string>			GetIndex(std::string host, std::string target) const;
		
// gets client_max_body_size
size_t						GetMaxBodySize(std::string host, std::string target) const;

// gets error_page
std::vector<ErrorPage>				GetErrorPage(std::string host, std::string target) const;

// gets autoindex
bool						GetAutoindex(std::string host, std::string target) const;

// gets return - ONLY RETURNS IF SET
ReturnDir					GetReturn(std::string host, std::string target) const;

// gets fastcgi_pass - ONLY RETURNS IF SET
std::string					GetFastCGIPass(std::string host, std::string target) const;

// gets allowed methods
bool						AllowMethod(std::string host, std::string target, std::string method) const;

// gets the first server that matches the host name
ServerContext					GetHostServer(std::string host) const;

// gets the first server that matches the host/target combo
host_target_pair				GetHostTargetServer(std::string host, std::string target) const;
```

### host_target_pair struct
host_target_pair is a std::pair<> wrapper that allows someone to save the host (servercontext) and a chosen target (locationcontext) for easy access.

```c++
struct host_target_pair : public std::pair<ServerContext, LocationContext> {
	ServerContext server;
	LocationContext location;
};
```

**Misc available getters**
- `std::string GetConfigFile() const;` Gets the string containing the entire config file, without comments.
- `size_t GetServerContextAmount() const;` gets the amount of server contexts found
- `std::vector<ServerContext> GetServers() const;` gets the vector of server contexts for use. (See ServerContext class header for available getters within this context)

## ServerContext

Per `server` directive, a ServerContext class is created, creating a vector block per server. Each then contains the following variables:
```c++
std::vector<LocationContext>	_location_contexts;
std::pair<in_addr_t, int>	_listen;
std::vector<std::string>	_server_name;
std::string			_root;
std::vector<std::string>	_index;
int				_client_max_body_size;
std::vector<ErrorPage>		_error_page;
bool				_autoindex;
ReturnDir			_return_dir;
```

These are private variables that cannot be edited. Their data can be acquired for use through the following methods:

**Available getters**
// these getters do not throw as they are always set (except for error_page and return)
- `std::vector<LocationContext>	GetLocationContexts() const;` - Gets available location contexts (See LocationContext class header for available getters within this context)
- `std::pair<in_addr_t, int>	GetListen() const;` - Gets listen directive
- `in_addr_t			GetIPAddress() const;` - Gets IP address
- `int				GetPortNumber() const;` - Gets Port number
- `std::vector<std::string>	GetServerNameVector() const;` - Gets vector of server_name
- `std::string			GetRoot() const;` - gets root directive within server context
- `std::vector<std::string>	GetIndex() const;` - Get vector of indexes in `std::string` format.
- `int				GetClientMaxBodySize() const;` - Gets client_max_body_size in int form.
- `std::vector<ErrorPage>	GetErrorPage() const;` - gets vector of error_page entries in format `ErrorPage`. (See ErrorPage header for getters)
- `bool				IsErrorPageSet() const;` - checks if error_page has been set or not

## LocationContext

Within each server different location contexts can be defined. These are then stored in a vector of LocationContext classes. Each class contains the following private variables:
```c++
LocationUri				_location_uri;
bool					_autoindex;
std::string				_root;
std::vector<std::string>		_index;
int					_client_max_body_size;
std::vector<ErrorPage>			_error_page;
std::string				_fastcgi_pass;
AllowedMethods				_allowed_methods;
ReturnDir				_return_dir;

```
These can be acquired with the following methods:

**Available getters**
These getters throw exception classes if accessed when they shouldn't be.
- `bool						IsSet(std::string key);` - can be used to check if a certain directive is set by passing a string of the directive in question (available directives: "autoindex", "root", "index", "client_max_body_size", "error_page", "fastcgi_pass", "allowed_methods", "return"), returns true if set, false if not set
- `LocationUri					GetLocationUri() const;` - Gets the uri of the location context in format LocationUri (see LocationUri header for more available getters.)
- `bool						GetAutoindex() const;` - returns true of autoindex is on, false if autoindex is off.
- `std::string					GetRoot() const;` - returns the root of the location context
- `std::vector<std::string>	GetIndex() const;` - returns available indexes for the location context as a vector of strings.
- `int							GetClientMaxBodySize() const;` - returns client_max_body_size in int.
- `std::string					GetFastCGIPass() const;` - returns a string of fastcgi_pass.
- `std::vector<ErrorPage>		GetErrorPage() const;` - returns a vector of type ErrorPage (see ErrorPage header for information about getters)
- `AllowedMethods				GetAllowedMethods() const;` - returns AllowedMethods in type AllowedMethods. (Check AllowedMethods for getters)

### Available directive classes
Some variables within the server and location contexts share the same custom datatype for easy use. They also contain private variables and can only be accessed through the following methods.

#### ErrorPage
- `std::string			GetUri() const;` - Gets error_page uri
- `std::vector<int>	GetCodes() const;` - Gets the error codes that belong to a certain uri in a vector of ints.
- `void				PrintCodes() const;` - just prints codes and the uri.

#### LocationUri
- `std::string getUri() const;` - retrieves parsed URI from URI class
- `URI			getURIClass() const;` - retrieves entire URI class of that location target
- `std::string getInputURI() const;` - returns the UNPARSED URI
- `bool IsDirectory() const;` - checks if URI is a directory.

#### AllowedMethods
- `bool GetGET() const;` - returns if GET method is allowed
- `bool GetPOST() const;` - returns if POST method is allowed
- `bool GetDELETE() const;` - returns if DELETE method is allowed

### Misc information

#### ConfigValues class
The config values class is the base class of ServerContext and LocationContext, the two share some variables such as:
root, index, client_max_body_size, error_page, autoindex, root and return.
It also has the appropriate getters for these functions and contains most exception classes for custom messages.

ServerContext has the unique variables:
listen and server_name

LocationContext has the unique variables:
fastcgi_pass and allowed_methods

Except for the getters, the class also has some pure virtual methods:
```c++
virtual void InitChecklist() = 0;
virtual int IsDirective(std::string directive) = 0;
virtual void GetDirectiveValuePairs(std::string data){ static_cast<void>(data); throw MethodNotSetException("GetDirectiveValuePairs()");}
virtual void SetValue(int directive, std::string value) = 0;
virtual void CheckListVerification() = 0;
```

These have been defined in both the Server and Location Contexts.
