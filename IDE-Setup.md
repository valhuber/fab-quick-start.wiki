## Debugging
Python works with a number of debuggers, such as PyCharm.  You can use these to debug your own code, or to explore the internal operation of FAB.

### PyCharm
For example, you can install the community version of PyCharm, and then use Run > Edit Configurations... to set up a flask environment as [explained by Miguel Grinberg](https://blog.miguelgrinberg.com/post/setting-up-a-flask-application-in-pycharm).  This enables you to run or debug a flask application (here, composite_keys):

### VSCode
You can also use VSCode.   Install it, and Customize > Tools and languages > Python:

Next, create a workspace, and add your project (e.g., nw).  VSCode will ask to activate your venv, say yes.
To run your fab app, open a terminal window.

You can debug your own code.  Create a debug launch configuration, and select python / currently active file.

You can now run the currently selected file in the debugger.

#### VSCode - Possible Issues

You may observe that code running in PyCharm fails on VSC, or the terminal.  That is because PyCharm updates the PythonPath to your project.

For VSC, you almost certainly want to add this to your launch configuration:
```
"env": {"PYTHONPATH": "${workspaceFolder}:${env:PYTHONPATH}"}
```

To make it run from terminal, you may need to update the path (```sys.path.append()```), like this:

```python
"""
PyCharm sets PythonPath to the root folder, VSC does not by default - imports fail
Hence, add this to the launch config:
"env": {"PYTHONPATH": "${workspaceFolder}:${env:PYTHONPATH}"}

ref: https://stackoverflow.com/questions/53653083/how-to-correctly-set-pythonpath-for-visual-studio-code
"""

import os
import sys
from datetime import datetime

from sqlalchemy import inspect, MetaData
from sqlalchemy.ext.declarative import declarative_base

cwd = os.getcwd()   # eg, /Users/val/python/pycharm/python-rules/nw/trans_tests
required_path_python_rules = cwd  # seeking /Users/val/python/pycharm/python-rules
required_path_python_rules = required_path_python_rules.replace("/nw/trans_tests", "")

sys_path = ""
required_path_present = False
for each_node in sys.path:
    sys_path += each_node + "\n"
    if each_node == required_path_python_rules:
        required_path_present = True

if not required_path_present:
    print("Fixing path (so can run from terminal)")
    sys.path.append(required_path_python_rules)
else:
    pass
    print("NOT Fixing path (default PyCharm, set in VSC Launch Config)")

path_info = "Run Environment info...\n\n"\
            + "Current Working Directory: " + cwd + "\n\n"\
            + "sys.path: (Python imports)\n" + sys_path + "\n"\
            + "From: " + sys.argv[0] + "\n\n"\
            + "Using Python: " + sys.version + "\n\n"\
            + "At: " + str(datetime.now()) + "\n\n"
print("\n" + path_info + "\n\n")
```
You may also observe module not found bugs.  Try setting [python.analysis.disabled](https://code.visualstudio.com/docs/python/settings-reference) to inherit-non-class.

You may also see import errors such as ImportError: No module named xxx.  Check your launch configuration for "env": {"PYTHONPATH": "${workspaceRoot}"}:
