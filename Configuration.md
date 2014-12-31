Pushpin has two primary configuration files: pushpin.conf and routes. The pushpin.conf file refers to the routes file via the `routesfile` field:

    [proxy]
    routesfile=routes

If a relative path is used, then the file is looked up relative to the location of pushpin.conf.

Routes
======

The routes file is a text file where each line represents a proxying route. The format of each line is a route condition and then one or more routing targets, all separated by spaces.

For example, here's a simple routes file containing one line:

    * localhost:8000

This single route means proxy any incoming HTTP request or WebSocket connection to a server running on port 8000 of the same machine.

You can also specify more than one target. In that case, the later targets will be attempted for delivery if the earlier ones fail.

    * target1:8000 target2:8000 target3:8000

The route condition may be a full domain or an asterisk to indicate any domain. Here's a routes file with some explicit domain routes and then a fallback:

    example.com 192.168.1.100:80
    example.net 192.168.1.101:80
    * 192.168.1.102:80

If an incoming request's Host parameter matches "example.com" or "example.net", then one of the domain-specific routes will be used. Otherwise, the last route will be used as a catch-all. Partial wildcards (e.g. "example.*") are not supported. Note that the ordering of the lines does not matter. The following file would produce the same results:

    example.com 192.168.1.100:80
    * 192.168.1.102:80
    example.net 192.168.1.101:80

Further, there is only ever one possible route for a given incoming request, and Pushpin will prefer more-specific routes over less-specific routes. If two or more routes conflict with each other, then only the first will be used and the rest will be ignored.

Routing conditions and targets may contain optional parameters. For example:

    example.com,ssl=yes target1:443,ssl,insecure
    * target2:80

The above line would mean to route incoming HTTPS or WSS requests for example.com to target1, and the proxying should be done with SSL as well, but the certificate of the target server should not be checked. Requests for domains other than example.com, or non-SSL requests for example.com, would route to target2. For further details about parameters, see the [Condition Parameters](#condition-parameters) and [Target Parameters](#target-parameters) sections below.

ZeroMQ Targets
--------------

In addition to normal HTTP/WebSocket targets (indicated using the form `host:port`), Pushpin can route to ZeroMQ targets as well. The protocol used is [ZHTTP](http://rfc.zeromq.org/spec:33), which supports PULL/SUB and REQ/REP modes. Use a target of the form `zhttp/spec` for PULL/SUB and `zhttpreq/spec` for REQ/REP.

For example, here's how to route via REQ/REP:

    * zhttpreq/ipc://httphandler

Pushpin binds to the address spec. Handlers connect to it.

ZeroMQ targets can be useful if you want to write a backend GRIP service without a web server.

Condition Parameters
--------------------

* `proto={http|ws}`: Match only if the incoming connection uses a specific protocol.
* `ssl={yes|no}`: Match only if the incoming connection uses SSL or not.
* `path_beg={string}`: Match only if the first part of the request URI path matches this value. E.g. `path_beg=/mypath`.
* `path_rem={N}`: Remove N bytes from the beginning of the request URI before proxying. For example, if you want requests to `/mypath` to route to the target server's root, then you could do `path_beg=/mypath,path_rem=7`.
* `as_host={hostname}`: Override the Host header of the incoming request.
* `sig_iss={issuer}`: When signing outbound requests, use as the JWT `iss` claim field. Overrides `sig_iss` in pushpin.conf.
* `sig_key={key}`: When signing outbound requests, use as the JWT key. Prepend value with `base64:` to use a Base64-encoded binary key. Overrides `sig_key` in pushpin.conf.
* `id`: Set an optional identifier for the route. The id will be included in data emitted from Pushpin's stats socket.
* `prefix`: Prepend this value to all subscribed channel names. For example, if `prefix=app1-` is set for a route, and the target server uses a GRIP instruction to subscribe a client to channel "foo", then the client becomes subscribed to "app1-foo" instead.
* `aco`: Enable auto cross-origin mode, which provides automatic CORS and JSONP wrapping as-needed. Overrides `auto_cross_origin=false` in pushpin.conf.
* `jsonp_mode={basic|extended}`: In basic mode, the HTTP response body is wrapped in the JSONP callback. In extended mode, the entire HTTP response (headers and all) are encoded in JSON and then wrapped in the JSONP callback. The extended format is the same as expected by [Pollymer](/fanout/pollymer). Default is extended.
* `json_cb={param}`: Specify the query parameter that specifies the JSONP callback to use. Default is "callback".
* `json_body={param}`: Specify a query parameter that contains a JSON body for a JSONP request. If a client provides this query parameter, then the request body will be the query parameter's value with Content-Type application/json. The presence of this parameter is enough for the request to be considered a JSONP request, as long as `json_defcb` is also specified for the route. Otherwise, the client will need to supply a callback query parameter.
* `json_defcb={name}`: The default JSONP callback name to used. This only comes into play if the query parameter specified by `json_body` is detected in a request but without a callback parameter.
* `orig_headers`: Magic parameter to help enable perfect header preservation across proxying. You almost certainly don't need this, but if you think you do, then ask about it on the mailing list. Used by [WebhookInbox](http://webhookinbox.com/).

Target Parameters
-----------------

* `ssl`: Connect to target using SSL.
* `insecure`: When connecting using SSL, don't fail if the certificate is invalid.
* `untrusted`: Don't allow proxying to the internal network (specifically, the policies allowed by Zurl).
* `host={hostname}`: Override the Host header when proxying. Similar to the Condition Parameter `as_host`, except per-target.
* `sub={channel}`: Automatically subscribe connection to channel. Useful for testing with a target WebSocket server that doesn't support GRIP. (WebSocket only)
* `over_http`: For WebSocket connections, use HTTP to communicate with the target server. (WebSocket only)
* `ipc_file_mode={mode}`: For ZeroMQ targets using an ipc spec, set the permissions of the FIFO object using octal. E.g. `ipc_file_mode=777`.

Pushpin.conf
============

TBD.