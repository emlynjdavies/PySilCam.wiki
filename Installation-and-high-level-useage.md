# Entry point usage

Usage:

`silcam acquire <configfile><datapath> `

`silcam process <configfile> <datapath> [--nbimages=<number of images>] [--nomultiproc]`

`silcam realtime <configfile> <datapath> [--discwrite] [--nomultiproc]`

`silcam -h | --help`

`silcam --version`

Arguments:

`acquire` Acquire images

`process` Process images

`realtime` Acquire images from the camera and process them in real time

Options:

`--nbimages=<number of images>` Number of images to process.

`--discwrite` Write images to disc.

`--nomultiproc` Deactivate multiprocessing.

`-h --help` Show this screen.

`--version` Show version.


# Setup and testing

## Install and setup python

install conda →  https://www.anaconda.com/download/ Python 3.6 version

Anaconda Prompt may be used for the following

Create a virtual environment (preferably containing a username) using : `conda create -n <name of the environment> python=3.5 scikit-image pandas seaborn`

Unix: `source activate sctest`  (Windows: `activate sctest`)

`conda install --yes -c cogsci pygame psutil sphinx sphinxcontrib pyserial seaborn pyserial setuptools`

`yes | pip install tensorflow==1.1.0 tflearn h5py cmocean psutil openpyxl Sphinx sphinxcontrib-napoleon`

## Install and setup PySilCam

Use a location with some available disc (maybe 10GB) space on computer

`git clone git@github.com:emlynjdavies/PySilCam.git

`cd PySilCam`

## Setup pysilcam

Unzip the trained tensorflow model from [here](https://github.com/emlynjdavies/PySilCam/wiki/tflmodel/tflmodel.zip)

The config.ini file (example in the pysilcam folder) assumes you put these files here: 'C:/model/'

Change the model_path config line if you unzip the model to a different location.

`python setup.py develop`

`python setup.py test`

--

If silcam fails(might be a windows only problem) with a stacktrace that ends with the following:

> ``from . import _imaging as core``

> ``ImportError: DLL load failed: The specified module could not be found.``

you need to do the following:

`pip uninstall pillow`

`pip install pillow==4.0.0`

--

`cd ../`

`mkdir test`

`cd test`

`silcam acquire`

check 'images' are acquiring and ctrl-c to stop. Do not leave this running for long because your disc will fill up!

delete all .silc files

# Making changes

* Use your github user account or create one
* Follow instructions here for generating ssh key and adding it to github: [https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)
* Clone from github at: emlynjdavies/pysilcam:

`git clone https://github.com/emlynjdavies/PySilCam`
* Move to the repo:

`cd PySilCam`
* Make a new branch for working on changes to the code:

`git branch editing_branch_name`
* Checkout the new branch:

`git checkout editing_branch_name`
* Make some edits to the repo
* Add the files to commit:

`git add changed_file`
Commit your changes:

`git commit -m "description of change"`
* Push your changes:

`git push --set-upstream origin editing_branch_name`

`git push`
* Create pull request on github
  * Review required
  * Conflics will be resolved and changes merged into the master branch, called 'public'