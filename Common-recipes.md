This page will collect some common graph recipes.

# Useful CSV features

A CSV configuration file specifies an analysis graph by listing each module, one line at a time.  In each line, the fields are as follows:
1. Unique name of the module, which will be used by subsequent modules to refer to this one
1. Plugin name which implements this module.  These are found in the `snewpdag/plugins` directory and its subdirectories.  To refer to a plugin a subdirectory (such as the plugin in `snewpdag/plugins/gen/TrueTimes`), the name is `gen.TrueTimes`.
1. List of modules to observe, identified by their unique names.  Separate the module names by commas.  When the upstream module has an update to send further down the graph, it'll call the appropriate method (such as `alert()`) of the present module.
1. Arguments.  This takes the form of a python dictionary, but without the enclosing curly brackets.

Any further fields are ignored.

## Comments

In a CSV file, you can insert comment lines by starting them with 5 commas, and then enclosing the comment in double quotes.

    ,,,,,"This is a comment"

## Environment variables

You can substitute values from environment variables into your argument lists by prefixing the variable name with a `$`.
For instance, you might specify an average event yield for a generator with the argument

    'sig_mean': $YIELD_SNOPLUS

If you need to substitute a string, remember to enclose the substitution with single quotes, i.e., the substitution will take place between the single quotes:

    'sig_filename':'$MODEL_PATH'

It is recommended that you list all the environment variables in comments at the top of your CSV file, e.g.,

    ,,,,,"Environment variables:"
    ,,,,,"  YIELD_SNOPLUS = mean number of events at SNO+"
    ,,,,,"  MODEL_PATH = neutrino lightcurve"

## Writing fields into the payload

It is often necessary to write something directly into the payload.  For instance, in a part of the graph which simulates the SNO+
detector, you will probably need to signal to downstream modules that it's SNO+ data coming down the line.  We use the `Write` plugin to do this.

    "SNOP-data","Write","SNOP-signal","'on':['alert'],'write':(('detector','SNOP'),)"

(`SNOP-signal` here refers to a previously defined module which simulates the SNO+ lightcurve.)

The argument list here tells `Write` that it will operate only on `alert` messages, and when it sees one, it will write the string 'SNOP' into the payload field `detector`.  The `write` argument takes a python tuple as an argument, in which each element is a 2-element tuple containing the field name and the value.  Since only one field is written here, the single element is followed by a comma to make sure python knows it's a tuple.

Another common use of `Write` is to specify filename patterns to be used by downstream modules to write output files.  For instance,

    "SN","Write","SN-times","'on':['alert','report'],'write':(('png_pattern','output/xwls-q$NBINS-{}-{}-{}.png'),('py_pattern','output/xwls-q$NBINS-{}-{}-{}.png'),)"

(In this case, the last comma is unnecessary, but it's often useful to keep it there just to make sure (if you delete one of the elements) that there's always a last comma to indicate that it's a tuple.)

These fields are passed downstream in the payload, and can be used by renderers to construct the filename of output files.  For instance,

    "dt1-render","renderers.Hist1D","dt1-acc","'on':['report'],'in_field':'hist1','title':'dt1','xlabel':'sec','ylabel':'entries','filename':'[png_pattern]','scriptname':'[py_pattern]'"

In this case, the `renderers.Hist1D` plugin will read `png_pattern` from the payload and use it to specify the name of the output plot file.  It will also read the `py_pattern` field from the payload to write the corresponding script file.

It is a common convention to include `-{}-{}-{}` in a filename.  In most cases, the three fields will be filled with the module name of the renderer, a count index (starting from 0, to ensure that the files don't overwrite eachother), and a burst identifier string read from the payload field `burst_id`.

It should be mentioned that using square brackets to indicate that an argument should be read from the payload must be implemented by the plugin by invoking the `snewpdag` library routine `fetch_field()`; it's not an automatic feature of plugins.  If you need to the feature, but the plugin doesn't use `fetch_field()` yet, feel free to update the code and check it in.

# Simulating a lightcurve

