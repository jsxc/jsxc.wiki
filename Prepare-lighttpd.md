Enable the `mod_proxy` module and add the proxy definition in `/etc/lighttpd/lighttpd.conf`
```
server.modules += ( "mod_proxy" )
proxy.server = (
  "/http-bind" => (
    ( "host" => "127.0.0.1", "port" => 5280 )
  )
)
```

Here is an alternative example of a vhost config.

In the `lighttpd.conf` enable the `mod_proxy` module. 
```
server.modules = (
       ...
      "mod_proxy"
     ...
)
...
# include all files that are under vhosts
include_shell "cat /etc/lighttpd/vhosts/*.conf"
```

and in `vhosts/cloud.myserver.com.conf`
```
$HTTP["host"] == "cloud.myserver.com" {
        ...
        proxy.server = (
                "/http-bind" => (
                        ( "host" => "127.0.0.1", "port" => 5280 )
                )
        )
}
```