
To proxy seedlink and datalink via websockets from Apache2 to [Ringserver](https://github.com/iris-edu/ringserver):

See the [Realtime Tutorial](https://crotwell.github.io/seisplotjs/tutorial/7_realtime.html) for how to configure the client javascript.

Assuming ringserver has `ListenPort 6382`

First enable all the mods you need:

`sudo a2enmod proxy proxy_http2 proxy_http proxy_wstunnel`

and then in your site's conf file:
```
    <IfModule mod_proxy.c>
        ProxyPassMatch "^/ringserver/(datalink)$" "ws://localhost:6382/$1"
        ProxyPassMatch "^/ringserver/(seedlink)$" "ws://localhost:6382/$1"
        ProxyPass "/ringserver" "http://localhost:6382"
        ProxyPassReverse "/ringserver" "http://localhost:6382"
    </IfModule>
```


Then try a url like:
```
http://your.server.name/ringserver/id
```
and then modify your realtime js file to connect to
```
ws://your.server.name/ringserver/datalink
```
like:
```
const datalink = new seisplotjs.datalink.DataLinkConnection(
  "ws://thecloud.seis.sc.edu/ringserver/datalink",
    packetHandler,
    errorFn);
```

Note that only the ListenPort is valid for http and/or web sockets. The raw seedlink and datalink ports can't do this.

