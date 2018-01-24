This is a bootstrap guide for the PyCharm IDE at Pixar. Note the following

Step-by-step guide
We use PyCharm's Project Structure (which sets PYTHONPATH) here to insert dependencies, docker may be preferred for more robust development environments.

1. Ensure you have git installed with $ git --help
1. Install PyCharm
1. Grab the free version or the professional version from https://www.jetbrains.com/pycharm/download and follow the install instructions from the link on the left
1. I recommend the pro version for things like the Profiler, Remote development tools, and Perforce integration
1. clone the code down say to /path/to/code
1. Open the code in PyCharm
1. Start PyCharm following their quick start guide up to the Welcome Screen part. When there click Open and select the path the cloned code. NOTE: If you accidentally chose "Create a New Project" no worries, just select File -> Open and navigate to the cloned code. Then select to open in a new window.
1. In the left-hand panel expand the code and open some tests

## Run and Debug the tests
1. Open File -> Settings and search for "test runner", under "Python Integrated Tools" select "Unittests" from the drop down for "Default test runner"
1. Right click inside the test file towards the top of the file and select "Run 'Unittests in ...'"
1. Click in the margin of the file somewhere on line 16 next to the final assertEqual to create a debug point
1. Right-click towards the top of the file again but this time select "Debug 'Unittests ..."
1. When evaluation stops, look at the Debug panel at the bottom of PyCharm and look into some variables in the bottom
1. Mouse over without clicking the various arrow buttons ("step" options) to see what each does, then press the "Step Into" option to step into/over some things