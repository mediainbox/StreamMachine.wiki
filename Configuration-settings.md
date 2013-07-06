StreamMachine uses Flatiron's [nconf](https://github.com/flatiron/nconf) to load in its configuration.  That means that configuration can be set via a JSON config file, environment variables or command line options.

For typical production settings, though, a config file will be your best choice.  The config file must be valid JSON, so watch your commas, your quoted keys, etc.

## port

* Modes: Slave, Standalone

What port should we listen on for end-user connections?

## source_port

* Modes: Master, Standalone

What port should we listen on for Icecast source connections?

## master

* Mode: Master

Configures the master mode's __master port__ and slave listening.

* __port:__ What port should the master listen on for slave connections and the admin UI/API?
* __password:__ Secret string used by slaves to authenticate themselves to the master server.

## slave

* Mode: Slave

Tells the slave mode instance where to find its master.

* __master:__ URI for the master instance, prefixed with "ws://" to indicate that it is a WebSockets connection.  Should include a query option of `?password=PASS`, where PASS is the password set in the master section of the master server.

## redis

* Mode: Standalone, Master

Configure a [Redis](http://redis.io/) server to use for persisting configuration changes.

* __server:__ URI for the Redis server.

## log

* Modes: Master, Standalone, Slave

The log section takes nested configuration for each possible log output.  Most of the time, a value of _true_ will turn the logging output on with the default options, while a hash value will allow you to tweak the config settings.

All logging outputs will take a `level` key that determines what level of output messages will be included.  Typical levels are `error`, `alert`, `event`, `info`, `debug`.  In each case, selecting a level will also include all the levels above it (so `debug` would include `info` messages, `event` messages, etc).

### stdout

If `true`, turns console logging on.  Accepts any options supported by the [Winston Console transport](https://github.com/flatiron/winston#console-transport).

### json

Writes messages to a log file.  Accepts any options supported by the [Winston File transport](https://github.com/flatiron/winston#file-transport).

### campfire

Sends logging messages to a [Campfire](http://campfirenow.com/) chat room.

* __account:__ Campfire account
* __token:__ Campfire API token
* __room:__ ID number of the Campfire room to which messages should be posted

### w3c

Logs request stats to a W3C-format log file that can be read by analytics packages designed for Shoutcast log output.  

* __file:__ Path to the log file that should be written

Should use the `request` logger level.

### cube

Log listened minutes to the [Cube](http://square.github.io/cube/) time series database.  Each minute of listening is recorded into the database, along with some client information from the request headers.

* __server:__ URI for the Cube server's collector
* __event:__ Event key to use for listened minutes

Hardcoded to listen to the `minute` logger level.

## alerts

* Modes: Master, Standalone, Slave

The alerts object configures alert notifications.  Alerts can be sent via email, and are also sent to the normal logging system with the `alert` level.

### email

Sets up the server to use email to send alert notices.  Uses [Nodemailer](https://github.com/andris9/Nodemailer) internally to send emails, so most email options and supported configurations will come from that project.

* __mailer_type:__ Nodemailer transport to use for email. Supported options include __SMTP__, __SES__ (Amazon's Simple Email Service) and __sendmail__ (for a locally-configured Sendmail binary).
* __mailer_options:__ Options to pass to the transport. Defined by Nodemailer.
* __email_options:__ Options to merge into the generated email.  Should include __from__ and __to__.