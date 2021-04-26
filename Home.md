# The Supernova Neutrino Early Warning Pointing Directed Acyclic Graph.

The calculation engine for SNEWS2 pointing and possibly other burst-related ephemera.

The contents of this page were drawn from discussions before and around the SNEWS workshop of 19-20 June 2020, the workshop itself, and subsequent SNEWS calls.  It is meant for discussion, in particular on the Slack channel.

## Output

(Decided at SNEWS call of 14 July 2020)

1. The output of SNEWS pointing will be an all-sky map in which the value of each pixel is a probability.
   1. LIGO/Virgo use a HEALPix projection in [FITS format](https://emfollow.docs.ligo.org/userguide/tutorial/skymaps.html), which is widely used. Visualizers are readily available.
   1. Python has an official library, healpy, which reads and writes FITS files.
1. The probabilities in the pixels will incorporate systematic uncertainties.
1. The skymap resolution (or, alternatively, _N_<sub>side</sub>, the number of divisions along the side of a base-resolution pixel) will be determined by the resolution of the output, rather than in advance.
1. Following LIGO/Virgo convention, the HEALPix projection will use the celestial (equatorial) frame with nested ordering.

## Combination of pointing information

1. An input or internal pointing result can take one of two forms:
   1. An all-sky map of probabilities reflecting statistical uncertainties
   1. A direction in equatorial coordinates, with a likelihood profile, covariance matrix, or other parameterization reflecting statistical uncertainties
1. Different methods of calculating skymap probabilities can be implemented as
separate plugins.
   1. Taking measured time delays as true values (or best estimates) is quickest, but is most optimistic.
   1. Toy MC evaluation takes longer, is usually more accurate, but can return artificially reduced values in situations with fake solutions.
1. Experiments and methods may have common systematic uncertainties, such as variations due to different supernova models. SNEWS should identify different classes which can be combined under different circumstances.
1. Systematic uncertainties may be represented by intervals in coordinates (assuming they can be combined as if Gaussian), or as a skymap of shifts.

## Pointing from individual experiments

1. Individual experiments will provide pointing and uncertainties as in the previous section.
1. Examples of possible correlated systematic uncertainties:
   1. common supernova models
   1. common detector response models, such as the pointing resolution of IBD events in a Gd-loaded water Cherenkov detector
1. Pointing based on aggregate quantities from individual experiments
   1. The main aggregate quantities are expected to be times of agreed-upon features in the time series observed at each experiment.
   1. Individual experiments will provide relevant uncertainties.
   1. As in the previous section, possible correlated systematic uncertainties include the use of common models for the the supernova or detector response.

## Pointing based on combination of time series

1. Each time series will consist of “physics” events (i.e., removing those due to known instrumental effects) for a given channel, and a background model for that channel.
   1. Example background models include a uniform distribution over the time window, a proportion of observed events, or a combination of models.
   1. Another possibility is to assign a weight to each event, reflecting the background and cross-talk contribution.
1. Alternatively, the time series may be binned with some agreed bin width, in which case each experiment can correct it for background and response. However, do bins need to be aligned?
   1. A time series from IceCube, for instance, will take this form, with time bin widths on the order of ms.
1. Detector response and acceptance can sculpt the shape of each channel. Examples include energy and detector thresholds, rate limitations (multiple neutrino events in the same trigger window!), and flavor composition (via cross-talk between channels).
1. Some methods may exhibit biases when combining large and small samples.

## Other checks

1. We assume everyone will use UTC to represent time. At least several experiments (possibly all) use GPS for synchronization. It is expected that the synchronization (assuming no fixed offset) is better than within 1 &micro;sec, in which case it can be neglected as a systematic uncertainty.
   1. For instance, radio astronomy traditionally use maser clocks and GPS synchronization.  [SKA requirements](https://www.skatelescope.org/sadt/) appear to be much more stringent than for SNEWS.
1. What is the effect of saturation in case a supernova is too close? This situation may need a separate &quot;fire drill&quot;, as it is expected that only a small number of candidates could cause such a situation.

## Internal structure

1. Inputs, each with uncertainties and quality indicators such as goodness-of-fit:
   1. a direction **p**
   1. an aggregate _t_
   1. a time series _T_
1. Output: alerts _A_(**p**) which contains a direction **p** with its uncertainties and quality indicators
1. Six types of plug-ins:
   1. _T_<sub>1</sub>, _T_<sub>2</sub> &rarr; &Delta;_t_
   1. _t_<sub>1</sub>, _t_<sub>2</sub> &rarr; &Delta;_t_
   1. { &Delta;_t_ } &rarr; **p**
   1. { _t_<sub>i</sub> } &rarr; **p**
   1. { **p**<sub>i</sub> } &rarr; **p**
   1. **p** &rarr; _A_(**p**)
1. Plug-ins can be arranged in a directed acyclic graph.
1. It has been pointed out that for near supernovae, it may be useful to compare a pointing to a catalog of near progenitors. Yield could be used to as an indication for distance. However, this would require a detector-specific comparison with an expected yield at a nominal distance - and therefore carrying around such information (detector and yield) among the quality indicators.

