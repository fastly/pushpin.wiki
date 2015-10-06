```sh
sudo apt-get install pkg-config libqt4-dev libqca2-dev \
  libqca2-plugin-ossl libqjson-dev libzmq3-dev python-zmq \
  python-setproctitle python-jinja2 python-tnetstring \
  python-blist mongrel2-core zurl

git clone git://github.com/fanout/pushpin.git
cd pushpin
git submodule init && git submodule update
make

cp -r examples/config .
sed -i -e 's/localhost:80/0.0.0.0:8999/' routes && \
sed -i -e 's/push_in_http_addr=127.0.0.1/push_in_http_addr=0.0.0.0/' pushpin.conf

./pushpin
```