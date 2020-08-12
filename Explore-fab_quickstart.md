Use this page to explore fab_quickstart, the command line utility to generate fab `views.py` files.

The `faq_quickstart` project contains 2 main folders ([see the wiki for a screen shot]):(https://github.com/valhuber/fab-quickstart/wiki):
1. `nw`: is a fab project for a sqlite version northwind (nw), for illustration and testing.
It was built using the [QuickStart procedure](https://github.com/valhuber/fab-quickstart/wiki).
1. `fab_quick_start_util/fab_quick_start.py` code


## Pre Reqs

To get started, you will need:

* Python3: run the windows installer; on mac/Unix, consider [using brew](https://opensource.com/article/19/5/python-3-default-mac#what-to-do)
* virtualenv - see [here](https://www.google.com/url?q=https%3A%2F%2Fpackaging.python.org%2Fguides%2Finstalling-using-pip-and-virtual-environments%2F%23creating-a-virtual-environment&sa=D&sntz=1&usg=AFQjCNEu-ZbYfqRMjNQ0D0DqU1mhFpDYmw)  (e.g.,  `pip install virtualenv`)
* [VSCode](https://code.visualstudio.com) - any ide will do, though different install / generate / run instructions apply


## Project Installation
Get the project:
```
git clone https://github.com/valhuber/fab-quick-start.git
```

In VSCode Python Debug Console:

```
cd fab-quick-start
virtualenv venv
# windows: .\venv\Scripts\activate
source venv/bin/activate
pip install -r requirements.txt
```

In VSCode, you must also choose your Python Interpreter (e.g., `.\venv\bin\python`).

Note: Windows Powershell requires privileges as described [here](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershel)


## Generate views.py

Then, in VSCode, select Launch Config: `Python: Run Current File`,
for the file ```fab_quick_start.py```

Or, in a terminal window:
```
cd nw-app
python ../fab_quick_start_util/fab_quick_start.py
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
Since ```fab-quick-start``` is normally run via the command line, we must deploy to the PyPi site.

Using [this reference](https://packaging.python.org/tutorials/packaging-projects/)...

Acquire the setup software (initial, 1-time setup):
```
cd fab-quick-start
deactivate
python setup.py install
python3 -m pip install --user --upgrade twine
python3 -m pip install --user --upgrade setuptools wheel
```

Creating the `dist`, **first time**
Get a [Saved API Key](https://test.pypi.org/manage/account/#api-tokens)

```
cd fab-quick-start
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
deactivate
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
(venv) val@valMbp fab-quick-start % fab-quick-start
Traceback (most recent call last):
  File "/Users/val/python/vscode/fab-quick-start/venv/bin/fab-quick-start", line 5, in <module>
    from fab_quick_start_util import start
ImportError: cannot import name 'start' from 'fab_quick_start_util' (/Users/val/python/vscode/fab-quick-start/venv/lib/python3.8/site-packages/fab_quick_start_util/__init__.py)
(venv) val@valMbp fab-quick-start % 
```
