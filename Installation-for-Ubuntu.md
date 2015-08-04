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