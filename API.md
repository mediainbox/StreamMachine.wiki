# API

The StreamMachine API gives some information and manipulation options. 

All routes are handled in [api.coffee](https://github.com/StreamMachine/StreamMachine/blob/master/src/streammachine/master/admin/api.coffee).

## GETs

* GET `/api/streams` outputs the available streams, source status, or HLS information
  * GET `/api/streams/<stream_name>` outputs specific streams configuration information
* GET `/api/config` outputs all available configuration for the streams
  * GET `/api/streams/<stream_name>/config` outputs all available configuration for a single stream
* GET `/api/slaves` outputs for each stream master/slave status information
* GET `/api/listeners` couldn't get it to work but probably outputs the listener count

## POSTs

* POST `/api/streams/<stream_name>/metadata`
* POST `/api/streams/<stream_name>/promote` 
* POST `/api/streams/<stream_name>/drop`

## PUTs

* PUT `/api/streams/<stream_name>/config`

## DELETEs

* DELETE `/api/streams/<stream_name>`

