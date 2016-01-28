Here we'll go over how to set up Pushpin and its dependencies.

Binary packages
===============

If you're using Debian Jessie or Ubuntu 14.10+, then Pushpin can be installed via ``apt-get``:

    sudo apt-get install pushpin

If you're using Mac OS X with [Homebrew](http://brew.sh), then Pushpin can be installed via ``brew``:

    brew install pushpin

Otherwise, you'll need to install dependencies and build from source.

Dependencies
============

If you're using a recent version of Debian or Ubuntu, then all dependencies can be installed via package management:

    sudo apt-get install pkg-config libqt4-dev libqca2-dev \
      libqca2-plugin-ossl libqjson-dev libzmq3-dev python-zmq \
      python-setproctitle python-jinja2 python-tnetstring \
      mongrel2-core zurl

If you're on Mac OS X, then all dependencies can be installed via [Homebrew](http://brew.sh) and pip (``sudo easy_install pip``):

    brew install pkg-config zeromq qt qca qjson mongrel2 zurl
    sudo pip install pyzmq setproctitle jinja2 tnetstring

Building
========

To build Pushpin:

    git clone git://github.com/fanout/pushpin.git
    cd pushpin
    git submodule init && git submodule update
    make

Running
=======

To run Pushpin from within the source tree, grab the default config files and run:

    cp -r examples/config .
    ./pushpin

You can also install it:

    sudo make install

The ``routes`` config file should contain a line like this:

    * localhost:80

This means route all requests to localhost port 80. By default, Pushpin listens on port 7999. If you've got a webserver listening on port 80 then you can check that proxying is working by hitting port 7999.

The routes file may be edited while pushpin is running. It will notice and reread the file, with no restart needed.

Start on boot
=============

It's a good idea to have Pushpin managed by a system process manager so that it is run at boot.

For Ubuntu, here's an example Upstart config:

    description "pushpin"

    start on runlevel [2345]
    stop on runlevel [!2345]

    respawn
    exec /usr/local/bin/pushpin

Save this as ``/etc/init/pushpin.conf``. It assumes pushpin is installed in the default location. Then launch:

    sudo start pushpin

And here's an example Systemd config:

```
[Unit]
Description=pushpin

[Service]
Type=simple
ExecStart=/usr/local/bin/pushpin
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Save this as `/lib/systemd/system/pushpin.service`. It assumes pushpin is installed in the default location. Then launch:

```
sudo service pushpin start
```