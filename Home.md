# Possible installation issues (failed compilation of Cython extension):

## Missing compiler on Windows
`error: Microsoft Visual C++ 14.0 or greater is required. Get it with "Microsoft C++ Build Tools": https://visualstudio.microsoft.com/visual-cpp-build-tools/`

Solution: either install build tools from the provided link or check https://stackoverflow.com/questions/44951456/pip-error-microsoft-visual-c-14-0-is-required

## Python.h header file not available to GCC
`src/treadscan/cwrap.c:19:10: fatal error: Python.h: No such file or directory`

Solution: install `python3-devel` (or `python3-dev`, depending on your system/Linux distribution repository, some even have specific Python version packages, such as `python36-dev`). This package should provide the necessary header files for building Python extensions (https://stackoverflow.com/questions/31002091/what-is-python-dev-package-used-for).

## Broken `pip`
`FileNotFoundError: [Errno 2] No such file or directory: '/usr/local/bin/pip'`

Solution: `ln -sv $(which pip) /usr/local/bin/pip`. This creates a symbolic link at the correct location where an installation process looks for the executable. It's possible you might want to create a link to pip of a specific version, such as `pip3.8`. Just substitute `$(which pip)` with the specific version.

