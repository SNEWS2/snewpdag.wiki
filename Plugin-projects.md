This page lists potential plugin projects.  It may be easiest to start with utility and renderer projects, then move on to generators and calculators.

# Utilities

## Rebinner

This plugin would rebin a histogram.  One possible use case is to take a finely binned time distribution and rebin it with larger bins so it can be displayed more meaningfully.

To keep things simple, we expect only to combine integer numbers of bins, so nothing fancy needed here.


## Validator

This will check that a field has the proper form, and either clean it up or consume the action.  Then we don't have to have each downstream plugin repeat this sort of validation.

If the validator cleans up data and passes it on, then it will need to log what it did.  This can take the form of appending a message to a list of strings kept in the payload, perhaps under the key `log`.

We could have different validator plugins, or one big multi-function validator.



## Array validator

This plugin would take a field and check if it's a numpy.array.  If it isn't already a numpy.array, it will convert it to one.

If it's a list or tuple, it will check that all the elements are numbers or types which can be converted to numbers, such as numeric strings.  In fact, it may have to check this even if it's already a numpy.array (will need to check this).

If it's a string, it will parse it as a list of numbers.







# Renderers

It would be nice to have utilities which make nice-looking plots using matplotlib.  The output could be in png form.

Multiple histograms on a single plot.

Different histogram styles, e.g., line, bar chart, etc.

Statistics, such as printing the underflows, overflows, mean, and rms somewhere on the plot.

Other sorts of text, located within the histogram box.

We should also have renderers whose sole job is to dump plot data into a file.

Same thing for skymaps.



# Generators



# Calculators

## Distance estimate

Using the [method of Segerlund, O'Sullivan, O'Connor](https://arxiv.org/abs/2101.10624).  Ideally would combine the data from as many experiments as possible.

## Feature detectors

Sharp drop, such as that expected if a black hole forms.

Long accretion, also possibly indicative of a black hole.

Secondary burst.

Feature detectors should give some indication of likelihood.
