Many API developers don't care about cross-origin restrictions. They build an API at "api.example.com", and they just want it to be usable by anyone from anywhere.

To help with this, the Pushpin proxy has a feature called Auto Cross-Origin. If enabled, Pushpin automatically provides CORS and JSONP wrapping on behalf of any backend servers.

Enabling
--------

To enable Auto Cross-Origin for all routes, set `auto_cross_origin=true` in the proxy section of pushpin.conf. To enable Auto Cross-Origin on individual routes, include the `aco` parameter in the route condition.

Congrats! Your web service now works from everywhere and you can get on with your life.

Why inside the proxy?
---------------------

Even though it is possible for backend applications to handle CORS and JSONP on their own, and perhaps quite easily with the right web framework middleware, Pushpin's out-of-band push mechanism adds additional complexity here. CORS headers and JSONP framing need to be included in the POST publish commands sent to Pushpin, otherwise you end up with your non-realtime interactions succeeding but realtime interactions failing.

Having to include CORS information in published payloads is not so bad, as CORS is the modern way of doing things and developers should be quite familiar with it. However, we think it's terrible that anyone should have to write code related to JSONP in the present day. So, the main motivation of the Auto Cross-Origin feature is to relieve developers from having to maintain legacy JSONP code. That it also handles CORS is a nice bonus.

CORS
----

When the Auto Cross-Origin feature is enabled, `Access-Control-*` headers are automatically provided:

* If an HTTP response does not contain an `Access-Control-Allow-Origin` header, then include this header, set to the value of the request's `Origin` header or to "*".
* If an HTTP response does not contain an `Access-Control-Allow-Methods` header, then include this header, set to the value of the request's `Access-Control-Request-Method` header (if provided) or to "OPTIONS, HEAD, GET, POST, PUT, DELETE".
* If an HTTP response does not contain an `Access-Control-Allow-Headers` header, then include this header, set to the value of the request's `Access-Control-Request-Headers` header.
* If an HTTP response does not contain an `Access-Control-Expose-Headers` header, then include this header, set to the list of all other "non-simple" headers and non-CORS headers in the response.
* If an HTTP response does not contain an `Access-Allow-Credentials` header, then include this header set to "true".

JSONP
-----

If a GET request is received with a `callback` query parameter, then Pushpin will proxy the request out as a POST instead. The method can be overriden with the `_method` query parameter. Headers can be provided with the `_headers` query parameter containing a JSON object of header keys and values. The request body can be provided with the `_body` query parameter, containing arbitrary data. It is possible to fine-tune how JSONP works using Pushpin's various `jsonp_*` condition parameters in the routes file.

There are two JSONP response modes: basic and extended. The default is extended, where the entire HTTP response is encoded in a JSON value passed to the callback:

    HTTP/1.1 200 OK
    Content-Type: text/javascript

    callback({
        "code": 200,
        "reason": "OK",
        "headers": {
            "Content-Type": "text/plain"
        },
        "body": "{\"foo\": \"bar\"}"
    });

In basic mode, only the response body is provided:

    HTTP/1.1 200 OK
    Content-Type: text/javascript

    callback({"foo": "bar"});

Notably, in basic mode you lose access to the response code and headers. Also, the body *must* be JSON, whereas in extended mode the body can be arbitrary data.