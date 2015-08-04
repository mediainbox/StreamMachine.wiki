# Installation Instructions for Ubuntu

The following instructions are for Ubuntu 14.04 LTS.

StreamMachine is built using Node.js and has 3 possible running modes: 
* standalone
* master
* slave

Both standalone and master/slave modes can be run with or without Redis to store the configuration.

## Getting started in standalone mode

Start with a fully updated environment: 

```bash
apt-get update
apt-get upgrade
```

We'll need Node.js, npm, git and the legacy `node` command: 

```bash
apt-get install nodejs npm git nodejs-legacy
```

Let's now deploy the current StreamMachine `master` branch from git under `/srv`: 

```bash
cd /srv
git clone https://github.com/StreamMachine/StreamMachine.git
```

Make sure you're running the `master` branch: 

```bash
# git branch
* master
```

Install the dependencies: 

```bash
cd /srv/StreamMachine
npm install
```

Here's a simple configuration file for a standalone mode (adapt ports, names and credentials as required):

```json
{
  "port": 8001,
  "source_port": 8002,
  "log": {
    "stdout": true
  },
  "streams": {
    "test": {
      "key": "test",
      "root_route": true,
      "format": "mp3",
      "seconds": 3600,
      "metaTitle": "Testing",
      "host": "localhost",
      "source_password": "testing"
    }
  }
}
```

It's basically: 
* configuring a "test" stream in mp3 with a "testing" password
* listening on TCP/8002 for incoming audio (master)
* listening on TCP/8001 for streaming clients (HLS, icecast, raw...) (slave)
* logging on `stdout` everything

Now launch manually StreamMachine with the above configuration file: 

```bash
./streammachine-cmd --config ./config/standalone.json
```

You can now broadcast into the server's IP on port 8002 with corresponding credentials, and listen on port 8001 with your player: 
* http://a.b.c.d:8001/test for icecast
* http://a.b.c.d.:8001/test.m3u8 for HLS
* A playlist is available at http://a.b.c.d:8001/test.pls

Note that navigating over to http://a.b.c.d:8001/index.html should display "OK" if everything goes well.

## Getting started in Master/Slave mode

## Using Redis to store configuration

Instead of relying on JSON configuration files, StreamMachine can store and manage its configuration on [Redis](http://redis.io). This removes the dependency on JSON files, offers live configuration updating, redundancy, and overall a better experience. 

You can use a dedicated host for Redis or not, use [Redis replication](http://redis.io/topics/replication) or anything you might think is relevant for your use case.

### Install Redis

We'll here cover a simple PPA installation for Redis.

* Install a required software dependency if not available: 

```bash
sudo apt-get install -y software-properties-common
```

* Add the PPA for Redis: 

```bash
sudo add-apt-repository ppa:chris-lea/redis-server
```

* Install Redis: 

```bash
sudo apt-get install -y redis-server
```

* Configure Redis to listen on all interfaces (optional):

```bash
sudo sed -i -e 's/bind 127.0.0.1/# bind 127.0.0.1/' /etc/redis/redis.conf
sudo service redis-server restart
```

Verify Redis is answering (add `-h a.b.d.e` for remote check): 

```bash
$ redis-cli ping
PONG
```

## Use Redis backend with StreamMachine

In this case, no stream configuration is explicitly needed to start.

* An example configuration file can be: 

```json
{
  "port": 8001,
  "source_port": 8002,
  "log": {
    "stdout": true
  },
  "redis": {
    "server": "redis://a.b.c.d:6379"
  }
}
```

* Start your StreamMachine instance:

```bash
./streammachine-cmd --config /vagrant/config/standalone-redis.json
```

It shouldn't find any configuration available on Redis or anywhere.

* Create a new stream named `my_new_stream` using the API (there might be a better way but that's how I did it)

```bash
curl -F 'key=my_new_stream' http://a.b.c.d:8001/api/streams
```

* You can check there's a initial basic configuration by requesting the API:

```bash
curl  http://a.b.c.d:8001/api/streams/my_new_stream/config
```

* Create a JSON file containing the initial configuration for your stream (ie.: `my_new_stream.json`): 

```json
{
  "key": "my_new_stream",
  "root_route": true,
  "format": "mp3",
  "seconds": 3600,
  "metaTitle": "Testing",
  "host": "localhost",
  "source_password": "testing"
}
```

* Send the configuration to Redis: 

```bash
$ curl -H "Content-Type: application/json" -H 'Accept: application/json' -X PUT --data @config/my_new_stream.json http://a.b.c.d:8001/api/streams/my_new_stream/config
```

Note: you could as well have updated each entry manually, but it's a bit longer.

You should now be able to stream to your master StreamMachine host with the proper credentials and information.

Now, configuration will survive crashes and other daily casualties.
