Use this page to explore fab_quickstart, the command line utility to generate fab `views.py` files.

The `faq_quickstart` project contains 2 main folders ([see the wiki for a screen shot]):(https://github.com/valhuber/fab-quickstart/wiki):
1. `nw`: is a fab project for a sqlite version northwind (nw), for illustration and testing.
It was built using the [QuickStart procedure](https://github.com/valhuber/fab-quickstart/wiki).
1. `fab_quickstart` code; 2 main files, both of which are executable as described below.
   1. The main code is `fab_quickstart/base.py`.
   1. CLI code is `fab_quickstart/cli.py`


## Pre Reqs

To get started, you will need:

* Python3: run the windows installer; on mac/Unix, consider [using brew](https://opensource.com/article/19/5/python-3-default-mac#what-to-do)
* virtualenv - see [here](https://www.google.com/url?q=https%3A%2F%2Fpackaging.python.org%2Fguides%2Finstalling-using-pip-and-virtual-environments%2F%23creating-a-virtual-environment&sa=D&sntz=1&usg=AFQjCNEu-ZbYfqRMjNQ0D0DqU1mhFpDYmw)  (e.g.,  `pip install virtualenv`)
* [VSCode](https://code.visualstudio.com) - any ide will do, though different install / generate / run instructions apply


## Project Installation
Get the project:
```
git clone https://github.com/valhuber/fab-quickstart.git
```

In VSCode Python Debug Console:

```
cd fab_quickstart
virtualenv venv
# windows: .\venv\Scripts\activate
source venv/bin/activate
pip install -r requirements.txt
```

In VSCode, you must also choose your Python Interpreter (e.g., `.\venv\bin\python`).

Note: Windows Powershell requires privileges as described [here](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershel)


## Generate views.py

Then, in VSCode, select Launch Config: `Python: Run Current File`,
and run any of:
* `fab_quickstart/cli.py`, or
* `fab_quickstart/base.py`

Or, in a terminal window:
```
cd nw-app
python ../fab_quickstart/cli.py
```

Copy the console output over the `nw-app/app/views.py` file.


## Run generated fab app

In a terminal window:
```
cd nw
export FLASK_APP=app
flask run
```
Login as `admin`, `p`


## Deploy to Pypi
Since fab-quickstart is normally run via the command line, we must deploy to the PyPi site.

Using [this reference](https://packaging.python.org/tutorials/packaging-projects/)...

Acquire the setup software (initial, 1-time setup):
```
cd fab_quickstart
deactivate
python setup.py install
python3 -m pip install --user --upgrade twine
python3 -m pip install --user --upgrade setuptools wheel
```

Creating the `dist`, **first time**
Get a [Saved API Key](https://test.pypi.org/manage/account/#api-tokens)

```
cd fab_quickstart
deactivate
python3 setup.py sdist bdist_wheel
# verify this produced the dist folder; next command uploads to test Pypi
python3 -m twine upload --repository testpypi dist/*
```
User is `__token__`, pwd is **Saved API Key** (from above).

This should upload to the [Pypi site](https://test.pypi.org/project/FAB-Quickstart/)

To **re-upload:**
1. Delete the `dist` folder (and `build`, and `.egg`)
2. Alter the version number in `__init__`
```
python3 setup.py sdist bdist_wheel
python3 -m twine upload  --skip-existing --repository testpypi dist/*
```

To install (beware - may require 15 mins until new version is active.  You may want to `pip uninstall fab-quickstart` before the upload to be sure you have the latest.)
```
source venv/bin/activate
pip install -i https://test.pypi.org/simple/ fab-quick-start
cd nw-app
val@valMbp nw-app % fab-quick-start --help
```

Currently failing:
```
Traceback (most recent call last):
  File "/Users/val/.pyenv/versions/3.8.3/bin/fab-quickstart", line 6, in <module>
    from fab_quickstart.cli import start
  File "/Users/val/.pyenv/versions/3.8.3/lib/python3.8/site-packages/fab_quickstart/cli.py", line 2, in <module>
    from base import FabQuickStart
ModuleNotFoundError: No module named 'base'
val@valMbp nw-app % 
```
