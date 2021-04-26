# Utility plugins

## Pass

This plugin simply passes the action and payload along, printing out information on stdout along the way.  It's mostly used for debugging.

### Configuration

|field|type|description|
|-----|----|-----------|
|`line`|int|(optional) print a brief summary on stdout every n alerts.  0 turns off.  Default 100.|
|`dump`|int|(optional) dump the data payload to stdout every n alerts.  0 turns off.  Default 0.|

### Input

No requirements.

### Output

No requirements.

### Actions

* `alert`:  print a brief summary or dump the payload as dictated by the configuration.  Pass on payload unmodified.
* `revoke`:  dump the payload if `dump` is not 0.  Pass on payload unmodified.
* `reset`:  dump the payload if `dump` is not 0.  Pass on payload unmodified.
* `report`:  dump the payload.  Pass on payload unmodified.

## SeriesBinner


## BinnedAccumulator

