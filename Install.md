Here we'll go over how to set up Pushpin and its dependencies.

Binary packages
===============

If you're using Debian Jessie or Ubuntu 14.10+, then Pushpin can be installed via ``apt-get``:

```sh
sudo apt-get install pushpin
```

If you're using Mac OS X with [Homebrew](http://brew.sh), then Pushpin can be installed via ``brew``:

```sh
brew install pushpin
```

Otherwise, you'll need to install dependencies and build from source.

Dependencies
============

If you're using a recent version of Debian or Ubuntu, then all dependencies can be installed via package management:

```sh
sudo apt-get install pkg-config qtbase5-dev libzmq3-dev mongrel2-core zurl
```

If you're on Mac OS X, then all dependencies can be installed via [Homebrew](http://brew.sh):

```sh
brew install pkg-config zeromq qt5 mongrel2 zurl
```

Building
========

To build Pushpin:

```sh
git clone git://github.com/fanout/pushpin.git
cd pushpin
git submodule init && git submodule update
./configure --qtselect=5 && make
```

Running
=======

To run Pushpin from within the source tree, grab the default config files and run:

```sh
cp -r examples/config .
./pushpin
```

You can also install it:

```sh
sudo make install
```

The ``routes`` config file should contain a line like this:

```
* localhost:80
```

This means route all requests to localhost port 80. By default, Pushpin listens on port 7999. If you've got a webserver listening on port 80 then you can check that proxying is working by hitting port 7999.

The routes file may be edited while pushpin is running. It will notice and reread the file, with no restart needed.

Start on boot
=============

It's a good idea to have Pushpin managed by a system process manager so that it is run at boot.

Here's an example Systemd config:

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