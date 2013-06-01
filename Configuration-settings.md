## Standalone Options

### port

* Modes: Slave, Standalone

What port should we listen on for end-user connections?

### source_port

* Modes: Master, Standalone

What port should we listen on for Icecast source connections?

# Log Sections

Some parts of the config file contain nested objects.

## log

* Modes: Master, Standalone, Slave

The log object sets how logging will be done.  Several different logging 
types can be enabled:

* stdout: Log to the console
* campfire: Log to a Campfire chat room
* w3c: Log listening to a w3c-format log file
* cube: Log listened minutes to the [Cube](http://square.github.io/cube/) 
    time series database.

Each logging type can take a `level` that determines what messages will be 
sent to it.  Levels go from highest-precedence to lowest, and a logger will 
get any messages at or above the level for which it is configured.  The 
current levels are: `error`, `alert`, `event`, `info`, `request`, 
`interaction`, `minute`, `debug`.

The __campfire__ logger expects to be given `account`, `token` and `room` 
options.

The __w3c__ logger expects to be given a `file` option.

The __cube__ logger expects to be given `url` and `event` options.

## alerts

* Modes: Master, Standalone, Slave

The alerts object configures alert notifications.  

## master

* Mode: Master, Standalone

Configure the server 
