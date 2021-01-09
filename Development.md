# Development

snewpdag had its initial development in python 3.8.2.

It's recommended to use a virtual environment.  External packages (which can usually be installed using `pip`) include `numpy`
and `healpy`.  These should pull in `scipy` and `matplotlib` as well.

## pyenv

See [this primer on python virtual environments](https://realpython.com/python-virtual-environments-a-primer/) for information on virtual environments and how to install pyenv.  Once you have it set up, install the python version with `pyenv install 3.8.2`.  Then go to the parent directory for what you plan to be your development directory (here assumed to be `snewpdag`) and

    git clone git@github.com:SNEWS2/snewpdag.git
    pyenv virtualenv 3.8.2 snewpdag-venv
    cd snewpdag
    pyenv local snewpdag-venv

You can replace `snewpdag-venv` with `snewpdag`, since it's all right for the the virtual environment name (`snewpdag-venv`) to be the same as the working directory.

From here on, when you `cd` into the directory, it'll activate the virtual environment for you.  And when you leave the directory, it'll deactivate it for you.

## Branches

Like other SNEWS repositories, forking is not permitted.

Instead, develop your code in a branch.  When you're ready to push your commits, push it to the branch.  Then make a pull request.

## How to make a plugin

### Useful imports

    import logging
    import numpy as np
    import healpy as hp
    from snewpdag.dag import Node

### Define your class

The plugin derives from the `Node` class.

If your plugin takes arguments on construction, define them in the `__init__` method, and then forward the rest of the
keyword arguments to the parent initializer.

    class MyPlugin(Node):
      def __init__(self, myarg, **kwargs):
        self.myarg = myarg
        self.map = {}
        super().__init__(**kwargs)

Here I've also initialized the instance variable `map`, which will be used to hold data from the plugin's inputs.
The reason this is useful is because alerts typically come from one experiment, but calculations often involve the
data of more than one.  So an alert will trigger re-calculation based on the updated information from the
alerting experiment, which will of course still depend on data previously sent by the other experiments.

### The update() method

The main work of the plugin is done in the `update` method.  The signature is `update(self, data)`, where `data` is a
dictionary which contains the data with which to update the calculation.

The data dictionary will have the following fields:
|field|type|description|
|-----|----|-----------|
|action|string|alert action, either `alert` or `revoke`|
|history|tuple|list of plugin names. The last will be the source of the data.|
|_other_| |other fields to be transmitted|

    def update(self, data):
      action = data['action']       # the alert action, which is either 'alert' or 'revoke'
      source = data['history'][-1]  # the alert source
      if action == 'alert':
        # get set up for new data

        # update the data for this source and flag it as valid
        self.map[source] = data
        self.map[source]['valid'] = True

      elif action == `revoke':
        # get set up to revoke data (data from other experiments remains valid)

        # flag the data as invalid
        if source in self.map:
          self.map[source]['valid'] = False
        else:
          logging.error('[{}] revoke received for unknown source {}'.format(self.name, source))
          return

      else:
        logging.error('[{}] unknown action {}'.format(self.name, action)

At this point, start constructing the result of the calculation, which will be passed to the next plugin.
Here I've called it `ndata`.  Then check to see if there's any valid data with which to compute,
in which case the action for the next plugin will be `alert`.  If all the data for this plugin has
been revoked, then one can pass `revoke` to the next plugin.

At the same time, we start constructing the prior history.  Since most plugins will combine the results of
previous plugins, the history will take the form of a nested tuple.  (Don't add the name of your pluging;
that will be done when you call the `notify` method to transmit your results to downstream plugins.)

    ndata = {}
    hlist = []
    for k in self.map:
      v = self.map[k]
      if v['valid']:
        hlist.append(v['history'])
    ndata['action'] = 'revoke' if len(hlist) == 0 else `alert'
    ndata['history'] = tuple(hlist)

Now that the bookkeeping is done, you can proceed with your calculation.
Remember to check the data from each source is valid before you use it.
Then, when you're done and you've constructed `ndata` to be sent downstream,

    # notify
    self.notify(ndata)

You're done with the code.  Now add your class to `plugins/__init__.py` so it can be found by others.

**Upcoming change note:** `notify` will soon take the action and history as arguments,
instead of relying on the developer to add them to the input `ndata`, e.g.,

    self.notify(action_verb, tuple(hlist), ndata)

The history can
be given as `None`, to indicate that `notify` should simply append to whatever history
is in the `ndata` input (this would be appropriate if the node was a simple link in
a chain of nodes).

### Unit tests

With unit tests, you can construct contrived tests of your plugin by itself.  This is better done in isolation,
rather than by seeing it malfunction among a lot of other calculations.

Go to the `tests` directory and create a file named something like `test_myplugin.py`.  Import the following:

    import unittests
    from snewpdag.dag.app import configure, inject

Of course, you may also want to import `numpy` and `healpy` as well.

Then define a test case, in which you then write the individual tests.  The usual pattern is to set up the plugin as
a one-node DAG, construct an input data dictionary, and inject it into the DAG.  Then, extract the last data
with which the plugin notified its children (of which there aren't any, but the last data is stored anyway),
and make the usual test assertions against it.

    class TestMyPlugin(unittest.TestCase):
      spec = [                              # specification for an array of nodes
               {                            # each node is specified with a dictionary
                 'name': 'Node1',           # a name by which the node is referenced
                 'class': 'MyPlugin',       # the class
                 'kwargs': { 'myarg': 42 }  # initialization arguments (see MyPlugin.__init__)
               }
             ]
      nodes = configure(spec)               # construct the DAG

      data = [                              # an array of alerts
               {                            # each alert is specified with a dictionary
                 'name': 'Node1',           # the node to be notified with this alert
                 'action': 'alert',
               }
             ]
      inject(nodes, data)                   # send data through the DAG
      tdata = nodes['Node1'].last_data      # results of last calculation
      self.assertEqual(tdata['action'], 'alert')

Note that in the `data` dictionary, you don't have to give a `history` field, since there isn't any history at the point of injection.  The `notify` method constructs a history field if there wasn't one there before.  However, if your plugin needs to identify its sources, you'll need to pretend it comes from some input node:

    data = [ { 'name': 'Node1', 'action': 'alert', 'history': ('Input1',) },
             { 'name': 'Node1', 'action': 'alert', 'history': ('Input2',) } ]
    inject(nodes, data)
    tdata = nodes['Node1'].last_data
    self.assertEqual(tdata['history'], ( ('Input1',), ('Input2',), 'Node1' ) )

Note that the histories are tuples, which is why the extraneous-looking commas are necessary.

When you've written your test cases, you can use the command `python -m unittest snewpdag.tests.test_myplugin` from the root of your `snewpdag` directory.  When you want it to become a regular part of the unittests, add it to the `Makefile`.
