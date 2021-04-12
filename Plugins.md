# Plugins

This page describes plugins, including their configuration parameters, expected input payload, output payload, and actions.

## General

The following pertain to all plugins.

### Configuration

|field|type|description|
|-----|----|-----------|
|`name`|string|unique name of the plugin instance|
|`class`|string|name identifying the plugin class|
|`observe`|list(strings)|list of plugins to observe, identified by name|
|`kwargs`|dict|a dictionary of arguments and values|

### Input

|field|type|description|
|-----|----|-----------|
|`action`|string|the action verb, indicating which action the plugin is to take|
|`history`|tuple(strings)|names of plugins which have handled this payload|

### Output

|field|type|description|
|-----|----|-----------|
|`action`|string|the action verb, indicating which action the downstream plugin is to take|
|`history`|tuple(strings)|history of payload, with current plugin name appended|

### Actions

By default, `alert`, `revoke`, `reset`, and `report` actions are simply passed along, while `other` prints out an error message and is not passed along.  Override these methods to change the behavior.  It isn't necessary to override every action method; if the default behavior is what you want, don't override it.

## Calculation plugins

## Utility plugins

### Pass

This plugin simply passes the action and payload along, printing out information on stdout along the way.  It's mostly used for debugging.

#### Configuration

|field|type|description|
|-----|----|-----------|
|`line`|int|(optional) print a brief summary on stdout every n alerts.  0 turns off.  Default 100.|
|`dump`|int|(optional) dump the data payload to stdout every n alerts.  0 turns off.  Default 0.|

#### Input

No requirements.

#### Output

No requirements.

#### Actions

* `alert`:  print a brief summary or dump the payload as dictated by the configuration.  Pass on payload unmodified.
* `revoke`:  dump the payload if `dump` is not 0.  Pass on payload unmodified.
* `reset`:  dump the payload if `dump` is not 0.  Pass on payload unmodified.
* `report`:  dump the payload.  Pass on payload unmodified.

### SeriesBinner


### BinnedAccumulator




## Renderer plugins

### Histogram1D

### TimeProfile



## Generator plugins

### TimeDistSource

### TimeDist

### TimeSeries



