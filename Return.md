<!-- add this in target resolving / revolved path, obvisouly did not git add on the school computer whooo -->

## Return Directive
In some situations you may want to redirect pages. The `return` directive inside a location block enables you to redirect specified pages to a new location.

Return overrides the defined location path and returns status code 301. The path that is sent

```
location /tutorial/learning-nginx {
    return 301 /var/www/nginx/understand-nginx;
}
```

In our webserv, return will override the current created path and will serve the path given by return.
<!-- michelle and niks: agree? -->

