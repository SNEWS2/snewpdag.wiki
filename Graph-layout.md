This page proposes how different parts of the DAG are to be laid out for different purposes.

# Analysis graph

The analysis graph is the heart of the calculation to be performed by snewpdag in the event of a supernova.  It is expected to respond to multiple alerts arising from one supernova.

The input and output graphs may be connected to the analysis graph so the same calculation can be used in multiple circumstances.

# Input graphs

Input graphs produce payloads to be sent through the analysis graph.

## Hop input graph

This is the input which connects to the hop-based SNEWS infrastructure.  Alerts from different experiments will come in asynchronously and in series.

## Firedrill input graph

## MC trial input graph

This input graph is for running MC trials, as if the analysis graph was responding to multiple supernovae.


# Output graphs

## Hop output graph

The hop output graph consists of one node which formulates the hop message to send back to the hop-based SNEWS infrastructure.  It is unclear at this point whether a message needs to be sent back for just the first update, or for any update, or for any update but with a maximum rate.  In fact, does one need to send back a message at all, since the relevant information will be stored on disk and the coincidence will be reported in any case?

The "relevant information" will be calculated by the firedrill output graph and stored on disk.

## Firedrill output graph

A firedrill output graph (which is also used alongside the hop output graph, if needed) renders alert payloads onto disk.


## MC trial output graph

An MC trial output graph renders report paylods onto disk.

