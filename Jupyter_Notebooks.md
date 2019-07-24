# What is a jupyter notebook?

A jupyter notebook is an open-source browser based application which is a handy tool for writing code interactively. It lets you write code, view results and write up observations about the results all at the same place.

## How to install?

The easiest way to install jupyter notebook is to first install a package manager for Python like [anaconda](https://www.continuum.io/downloads) or [miniconda](https://conda.io/miniconda.html)(a minimalistic version of anaconda) and install it.
```
conda install jupyter notebook
```

For most use cases the packages below are also necessary
```
conda install numpy matplotlib
```

## What can I do with jupyter notebook?

* [Run python code](Link URL)
* [Visualize plots using matplotlib](Link URL)
* [Run HOOMD simulations](Link URL)

## How can I run a notebook on a cluster (feel free to fix up the messed up step numbers)?

1. `ssh` onto cluster and `cd` to the location you want to run the notebook
1. Start the notebook with `jupyter notebook --no-browser --port=8899`
1. Look at the output closely! You may get this `The port 8899 is already in use, trying another port.` If this happens **use the port it chooses in the next step** instead of `8899` so for example, if your output looked like this
```
[I 14:23:20.400 NotebookApp] The port 8899 is already in use, trying another port.
[I 14:23:20.403 NotebookApp] Serving notebooks from local directory: /home/nealeellyson
[I 14:23:20.403 NotebookApp] The Jupyter Notebook is running at:
[I 14:23:20.403 NotebookApp] http://localhost:8900/?token=e22d53bbddb431551791de00fb457dcc281bd87145fc80d4
``` 
you would use port `8900` in the step below, so you would replace `8899` with `8900`.

1. Open another terminal on your local computer and run `ssh -N -L localhost:8899:localhost:8899 user@host` for example: `ssh -N -L localhost:8899:localhost:8899 mikehenry@fry`
1. Copy and paste the link from the output of the `jupyter notebook` (if you get more than one link, use the one with `localhost` in it) you ran in step two into a web browser

You are now running a notebook on the cluster!

An explanation of the stuff above (optional)