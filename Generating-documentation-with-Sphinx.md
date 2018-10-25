### Procedure to generate the PySilcam documentation using Sphinx

- `pip install Sphinx`

- `pip install sphinxcontrib-napoleon`

- Create a docs folder in the pysilcam repository, at the same level as setup.py. It should look like:
  â€‹        pysilcam
  â€‹                __main_py
  â€‹                acquisition.py
  â€‹                process.py
  â€‹                ...
  â€‹        docs
  â€‹        setup.p

  If a docs folder already exists, make sure it is empty.

- In the docs folder, run : sphinx-quickstart
  Use the default configuration except for the following : 
  \> Separate source and build directories (y/n) [n]: y
  \> autodoc: automatically insert docstrings from modules (y/n) [n]: y
  \> Create Windows command file? (y/n) [y]: n

- In the file docs/source/conf.py, uncomment the following lines and adapt the path :
`  import os`
  `import sys`
  `sys.path.insert(0, os.path.abspath('../pysilcam'))`
  and add the napoleon extension:
  `extensions = ['sphinx.ext.autodoc', 'sphinxcontrib.napoleon']`

- from the docs folder, run :
  `sphinx-apidoc -f -o source/ ../pysilcam/`     (autogenerate documentation from python files)
  `make html`  (make sure make is installed on your computer)
- In docs/build/html, open modules.html. All the modules/classes/functions should be listed.

- The auto generation of the documentation does not include the \_\_main\__.py file. It has to be manually added in the pysilcam.rst that has been generated.

- .rst files can be added to the documentation. For example, if we add README.rst in the docs/source/ folder, it needs to be added in index.rst :

  â€‹

  .. toctree::
     :maxdepth: 2
     :caption: Contents:

     README

  When running make html, the text contained in the README file is included in the documentation.