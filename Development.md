# Development

snewpdag uses python 3.8.2.

It's recommended to use a virtual environment, in case we need to install some external packages.

# pyenv

See [this primer on python virtual environments](https://realpython.com/python-virtual-environments-a-primer/) for information on virtual environments and how to install pyenv.  Once you have it set up, install the python version with `pyenv install 3.8.2`.  Then go to the parent directory for what you plan to be your development directory (here assumed to be `snewpdag`) and

    git clone git@github.com:SNEWS2/snewpdag.git
    pyenv virtualenv 3.8.2 snewpdag-venv
    cd snewpdag
    pyenv local snewpdag-venv

You can replace `snewpdag-venv` with `snewpdag`, since it's all right for the the virtual environment name (`snewpdag-venv`) to be the same as the working directory.

From here on, when you `cd` into the directory, it'll activate the virtual environment for you.  And when you leave the directory, it'll deactivate it for you.

# Branches

Like other SNEWS repositories, forking is not permitted.

Instead, develop your code in a branch.  When you're ready to push your commits, push it to the branch.  Then make a pull request.
