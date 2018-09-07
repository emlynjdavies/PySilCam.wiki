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

## install and setup python

install conda →  https://www.anaconda.com/download/ Python 3.6 version

Anaconda Prompt may be used for the following

Create a virtual environment (preferably containing a username) using : `conda create -n <name of the environment> python=3.5 scikit-image pandas seaborn`

Unix: `source activate sctest`  (Windows: `activate sctest`)

`conda install --yes -c cogsci pygame psutil sphinx sphinxcontrib pyserial seaborn pyserial setuptools`

`yes | pip install tensorflow==1.1.0 tflearn h5py cmocean psutil openpyxl Sphinx sphinxcontrib-napoleon`

## install and setup PySilCam

Use a location with some available disc (maybe 10GB) space on computer

`git clone ssh://git@git.code.sintef.no/cam/pysilcam.git (may need access permission)`

`cd pysilcam`

## setup pysilcam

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