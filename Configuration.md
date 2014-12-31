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

Further, there is only ever one possible route for a given incoming request, and Pushpin will prefer more-specific routes over less-specific routes.

Routing conditions and targets may contain optional parameters. For example:

    example.com,ssl=yes target1:443,ssl,insecure
    * target2:80

The above line would mean to route incoming HTTPS or WSS requests for example.com to target1, and the proxying should be done with SSL as well, but the certificate of the target server should not be checked. Requests for domains other than example.com, or non-SSL requests for example.com, would route to target2. For further details about parameters, see the [Parameters](#Parameters) section below.

ZeroMQ Targets
--------------

In addition to normal HTTP/WebSocket targets (indicated using the form `host:port`), Pushpin can route to ZeroMQ targets as well. The protocol used is [ZHTTP](http://rfc.zeromq.org/spec:33), which supports PULL/SUB and REQ/REP modes. Use a target of the form `zhttp/spec` for PULL/SUB and `zhttpreq/spec` for REQ/REP.

For example, here's how to route via REQ/REP:

    * zhttpreq/ipc://httphandler

Pushpin binds to the address spec. Handlers connect to it.

ZeroMQ targets can be useful if you want to write a backend GRIP service without a web server.

Parameters
----------

TBD.

Pushpin.conf
============

TBD.