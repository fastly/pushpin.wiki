Pushpin consists of six processes: mongrel2, zurl, m2adapter, pushpin-proxy, pushpin-handler, and pushpin (the "runner"). In a basic setup you don't really need to think about this. Just run pushpin to start everything up, and terminate the process (or ctrl-c) to shut everything down.

If you'd prefer to individually manage any of these processes yourself, then adjust the "services" field in pushpin.conf. You can even choose to not use the runner at all. In that case, Pushpin's own processes can be launched as follows:

M2adapter process:

    m2adapter --config=/path/to/m2adapter.conf

Proxy process:

    pushpin-proxy --config=/path/to/pushpin.conf

Handler process:

    pushpin-handler --config=/path/to/pushpin.conf
