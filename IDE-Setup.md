## Debugging
Python works with a number of debuggers, such as PyCharm.  You can use these to debug your own code, or to explore the internal operation of FAB.

### PyCharm
For example, you can install the community version of PyCharm, and then use Run > Edit Configurations... to set up a flask environment as (explained by Miguel Grinberg](https://blog.miguelgrinberg.com/post/setting-up-a-flask-application-in-pycharm).  This enables you to run or debug a flask application (here, composite_keys):

### VSCode
You can also use VSCode.   Install it, and Customize > Tools and languages > Python:

Next, create a workspace, and add your project (e.g., nw).  VSCode will ask to activate your venv, say yes.
To run your fab app, open a terminal window.

You can debug your own code.  Create a debug launch configuration, and select python / currently active file.

You can now run the currently selected file in the debugger.

#### VSCode - Possible Issues
You may also observe module not found bugs, like this:

Per this, you can fix it by setting [python.analysis.disabled](https://code.visualstudio.com/docs/python/settings-reference) to inherit-non-class.

You may also see import errors such as ImportError: No module named xxx.  Check your launch configuration for "env": {"PYTHONPATH": "${workspaceRoot}"}:
