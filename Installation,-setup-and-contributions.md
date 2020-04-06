# Setup and testing

## Install and setup python

Please see the [README](https://github.com/emlynjdavies/PySilCam/blob/public/README.md) file for the latest details on how to install and setup.

## Setup pysilcam

Unzip the trained tensorflow model from [here](https://github.com/emlynjdavies/PySilCam/wiki/tflmodel/tflmodel.zip)

The config.ini file (example in the pysilcam folder) assumes you put these files here: 'C:/model/'

Change the model_path config line if you unzip the model to a different location.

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