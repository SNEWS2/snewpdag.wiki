# Generator plugins

These plugins generate alert data which mimic experiment output.  They are mostly intended for generating pseudo-experiments in a Monte Carlo trial.

In each case, one pseudo-experiment is generated for each `alert`.

## TimeDistSource

This is the base class of `TimeDist` and `TimeSeries`.

### Configuration

|field|type|description|
|-----|----|-----------|
|`filename`|string|filename containing time distribution|
|`filetype`|string|file format|

`filetype` can take the following values:
* `tn`: a two-column csv file of time (low edge of bin) and number of events in that bin.  The last bin is not used for generation so it can serve as the high edge of the time window.
* json`: a python-formatted dictionary.  The distribution is specified with the following elements:
  |field|type|description|
  |-----|----|-----------|
  |`n`|list(float)|number of events in each bin|
  |`tmin`|float|(optional)starting time of time distribution|
  |`tmax`|float|(optional)ending time of time distribution|
  |`t`|list(float)|(optional)low edges of time bins|

If `tmin` and `tmax` are specified, then `n` is assumed to be a list of equally spaced bins, with the number of bins given
by the length of `n`.  If instead of `tmin` and `tmax`, `t` is given, then unequal bins are assumed.

In the unequal bin case, `n` and `t` are truncated to the shorter of the two lengths, such that in the end `t` has one more element than `n` (to serve as the ending time).

It is assumed that the `t` array is sorted in increasing time.

### Input

No additional input required.  (No delay can be applied by this plugin; see TimeDist and TimeSeries.)

### Output

On alert, the following will be added to the payload:
|field|type|description|
|-----|----|-----------|
|`t`|numpy.array|low edges of time bins|
|`n`|numpy.array|bin contents|

`t` will have one more element than `n`, with the last element indicating the ending time.

### Actions

This plugin only responds to `alert`.  It follows the default behaviors for the other actions.



## TimeDist

This plugin sub-classes `TimeDistSource`.



## TimeSeries

This plugin sub-classes `TimeDistSource`.  It uses the time distribution from `TimeDistSource` to generate a series of event times.

### Configuration

In addition to those of `TimeDistSource`:
|field|type|description|
|-----|----|-----------|
|`mean`|float|mean number of expected background events to be generated on top of the signal|

### Input

|field|type|description|
|-----|----|-----------|
|`tdelay`|float|delay to be added to generated events|
|`times`|numpy.array|(optional) list of previously generated event times|

(The time units are whatever the input distribution uses.  Generally we expect the time unit to be seconds.)

### Output

|field|type|description|
|-----|----|-----------|
|`times`|numpy.array|list of event times|

This plugin will add to the existing tuple of event times.  If no tuple existed before, a new one will be created.  In this way, generators of different signals and backgrounds can be added by stringing them together.

### Actions

This plugin only responds to `alert`.  It follows the default behaviors for the other actions.
